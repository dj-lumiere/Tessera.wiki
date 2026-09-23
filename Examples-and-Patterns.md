# Examples and Patterns

The full programs live in `playground/`. The examples here are self-contained excerpts.

---

## Binary Search

```disl
routine binary_search(#arr: Ptr<I32>, %length: I64, %target: I32) -> I64
    block entry():
        jump loop(0, %length)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = %lo.sge(%hi)
        branch %done ? return(-1) : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %half: I64 = %hi.sub(%lo).sdiv(2)
        %mid:  I64 = %lo.add(%half)
        %v:    I32 := #arr[%mid]
        select:
            %v.eq(%target) -> return(%mid)
            %v.slt(%target) -> loop(%mid.add(1), %hi)
            _ -> loop(%lo, %mid)
```

**Key patterns:**

- Loop state lives in block parameters (`%lo`, `%hi`).
- `select` handles the three-way decision.
- Inline `return` covers both exits, so there are no wrapper blocks.

---

## Caesar Cipher

```disl
routine caesar_shift(%c: I8, %shift: I32) -> I8
    block entry():
        %is_upper: Bool = %c.sge(b'A').bitand(%c.sle(b'Z'))
        branch %is_upper ? shift_it() : return(%c)

    block shift_it():
        %offset:     I32 = %c.sub(b'A').to_i32()
        %shifted:    I32 = %offset.add(%shift).srem(26)
        %new_offset: I8  = %shifted.to_i8()
        %new_c:      I8  = %new_offset.add(b'A')
        return(%new_c)

routine caesar_encrypt(#text: Ptr<I8>, %length: I64, %shift: I32, #out: Ptr<I8>) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = %i.sge(%length)
        branch %done ? finish() : process(%i)

    block process(%i: I64):
        %c:     I8 := #text[%i]
        %new_c: I8  = caesar_shift(%c, %shift)
        #out[%i] = %new_c
        jump loop(%i.add(1))

    block finish():
        #out[%length] = b'\0'
        return()
```

**Key patterns:**

- `I8` arithmetic with byte literals: `%c.sub(b'A')`.
- Explicit width changes: `to_i32()` to widen, `to_i8()` to truncate.
- Routine parameters (`%shift`, `%length`, `#out`) are visible in every block.

---

## Dijkstra's Shortest Path

Condensed from `playground/dijkstra.disl`.

```disl
struct Edge
    to:     I64
    weight: I64

struct DijkstraEntry
conform Priority<DijkstraEntry>
    dist: I64
    node: I64

; lower distance = higher priority
routine DijkstraEntry.less(%a: Self, %b: Self) -> Bool
    block entry():
        %a_dist: I64  = %a.dist
        %b_dist: I64  = %b.dist
        %result: Bool = %a_dist.slt(%b_dist)
        return(%result)

; #adj[u] is a heap-allocated List<Edge>; #dist has %n slots
routine dijkstra(
    #adj:    Ptr<List<Ptr<List<Edge>>>>,
    %n:      I64,
    %source: I64,
    #dist:   Ptr<I64>,
    #alloc:  Ptr<Allocator>
) -> Void
    block entry():
        %pq_val: PriorityQueue<DijkstraEntry> = PriorityQueue<DijkstraEntry>.new(#alloc)
        #pq: Ptr<PriorityQueue<DijkstraEntry>> = alloca<PriorityQueue<DijkstraEntry>>([%pq_val])
        jump fill_inf(0, #pq)

    block fill_inf(%i: I64, #pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %done: Bool = %i.sge(%n)
        branch %done ? seed(#pq) : write_inf(%i, #pq)

    block write_inf(%i: I64, #pq: Ptr<PriorityQueue<DijkstraEntry>>):
        #dist[%i] = I64.MAX
        jump fill_inf(%i.add(1), #pq)

    block seed(#pq: Ptr<PriorityQueue<DijkstraEntry>>):
        #dist[%source] = 0
        %first: DijkstraEntry = DijkstraEntry { dist: 0, node: %source }
        #pq.push(%first)
        jump main_loop(#pq)

    block main_loop(#pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %empty: Bool = #pq.is_empty()
        branch %empty ? done(#pq) : dequeue(#pq)

    block dequeue(#pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %entry: DijkstraEntry = #pq.pop()
        %d:     I64  = %entry.dist
        %u:     I64  = %entry.node
        %best:  I64 := #dist[%u]
        %stale: Bool = %d.sgt(%best)
        ; re-push instead of decrease-key leaves stale entries — skip them
        branch %stale ? main_loop(#pq) : scan(%u, %d, #pq)

    block scan(%u: I64, %d: I64, #pq: Ptr<PriorityQueue<DijkstraEntry>>):
        #list: Ptr<List<Edge>> = #adj.get(%u)
        %len:  I64 = #list.length()
        jump edge_loop(0, %len, %d, #list, #pq)

    block edge_loop(%i: I64, %len: I64, %d: I64, #list: Ptr<List<Edge>>, #pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %done: Bool = %i.sge(%len)
        branch %done ? main_loop(#pq) : relax(%i, %len, %d, #list, #pq)

    block relax(%i: I64, %len: I64, %d: I64, #list: Ptr<List<Edge>>, #pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %edge:     Edge = #list.get(%i)
        %v:        I64  = %edge.to
        %w:        I64  = %edge.weight
        %new_dist: I64  = %d.add(%w)
        %best:     I64 := #dist[%v]
        %better:   Bool = %new_dist.slt(%best)
        branch %better ? improve(%i, %len, %d, #list, #pq, %v, %new_dist) \
                       : edge_loop(%i.add(1), %len, %d, #list, #pq)

    block improve(
        %i: I64, %len: I64, %d: I64,
        #list: Ptr<List<Edge>>,
        #pq:   Ptr<PriorityQueue<DijkstraEntry>>,
        %v: I64, %new_dist: I64
    ):
        #dist[%v] = %new_dist
        %entry: DijkstraEntry = DijkstraEntry { dist: %new_dist, node: %v }
        #pq.push(%entry)
        jump edge_loop(%i.add(1), %len, %d, #list, #pq)

    block done(#pq: Ptr<PriorityQueue<DijkstraEntry>>):
        #pq.free()
        return()
```

**Key patterns:**

- `Priority<T>` implemented by a plain `less` routine, with conformance declared on the struct.
- The collection value goes into a stack slot (`alloca<...>([%pq_val])`) so its `#self` methods can be called.
- Stale entries are skipped by comparing distances before relaxing.
- Nested loops (queue drain, then edge scan) carry all their state in block parameters.
- Long parameter lists span lines inside `( )`, and a long `branch` uses `\`.

---

## Lazy Segment Tree Ops

`playground/segment_tree_lazy_iterative.disl` implements `LazySegmentTree<T, L>` generically over the
`LazySegmentOps<T, L>` concept. To use it for range add / range sum on `I64`, give `I64` the required routines:

```disl
routine I64.combine(%self: Self, %right: Self) -> Self
    block entry():
        %sum: I64 = %self.add(%right)
        return(%sum)

routine I64.apply(%self: Self, %lazy: I64, %len: I64) -> Self
    block entry():
        %r: I64 = %self.add(%lazy.mul(%len))
        return(%r)

; T.identity() and L.identity() both resolve here when T = L = I64
routine I64.identity() -> Self
    block entry():
        return(0)

routine I64.compose(%self: Self, %older: Self) -> Self
    block entry():
        %sum: I64 = %self.add(%older)
        return(%sum)

routine I64.is_identity_lazy(%self: Self) -> Bool
    block entry():
        %r: Bool = %self.eq(0)
        return(%r)

; usage
%tree_val: LazySegmentTree<I64, I64> = LazySegmentTree<I64, I64>.new(%n, #alloc)
```

> A multi-type concept like this has no single `struct … conform` site. How its conformance is declared is still open.
> See [Roadmap](Roadmap#open-questions).

---

## Manual Union Pattern

Disl has no `union` keyword. A struct whose only field is a suitably aligned byte buffer gives the same layout, and
views are explicit pointer casts. From `playground/union_demo.disl`:

> The overlay is the right tool for **C ABI unions**. For everyday success/error values, use the stdlib
> [`Result<T, E>`](Standard-Library#result-typesresultdisl): its separate fields can be read from a value without a
> stack slot. `IntResult` below exists to show the mechanism.

```disl
struct UnionTwo<A, B>
require A: typename, B: typename
    @aligned(max(alignof<A>(), alignof<B>()))
    storage: Array<I8, max(sizeof<A>(), sizeof<B>())>

enum IntResultTag: I32
    Ok:  0
    Err: 1

struct IntResult
    tag: IntResultTag
    payload: UnionTwo<I64, I32>

routine IntResult.err(%code: I32) -> Self
    block entry():
        #payload_buf: Ptr<UnionTwo<I64, I32>> = alloca<UnionTwo<I64, I32>>
        zero<UnionTwo<I64, I32>>(#payload_buf, 1)   ; the I32 view covers only 4 of 8 bytes
        #err_view: Ptr<I32> = #payload_buf.cast<I32>()
        #err_view = %code
        %payload: UnionTwo<I64, I32> := #payload_buf
        %r: Self = Self { tag: IntResultTag.Err, payload: %payload }
        return(%r)

routine IntResult.print(#self: Ptr<Self>) -> Void
    block entry():
        %tag: IntResultTag := #self.tag
        switch %tag:
            IntResultTag.Ok -> print_ok()
            IntResultTag.Err -> print_err()
            _ -> unreachable

    block print_ok():
        #payload: Ptr<UnionTwo<I64, I32>> = #self.payload     ; field address
        #ok_view: Ptr<I64> = #payload.cast<I64>()
        %v: I64 := #ok_view
        ; ...
        return()

    block print_err():
        #payload: Ptr<UnionTwo<I64, I32>> = #self.payload
        #err_view: Ptr<I32> = #payload.cast<I32>()
        %code: I32 := #err_view
        ; ...
        return()
```

**Key patterns:**

- `sizeof`, `alignof`, and `max` size the storage at compile time.
- A pointer cast reinterprets the same bytes as a different type.
- An enum tag records which view is active. Checking it is the caller's job.
- Zero the storage before writing a view smaller than the union, so that loading the whole overlay never reads
  uninitialized bytes.
- Reading an overlay held as a value needs a stack slot (`alloca` → cast → load). This is why the stdlib `Result`
  uses separate fields instead.

---

## Allocator Pattern

```disl
routine create_data(#alloc: Ptr<Allocator>, %n: I64) -> Ptr<I32>
    block entry():
        #p: Ptr<I32> = alloc<I32>(#alloc, %n)
        %failed: Bool = #p.is_null()
        branch %failed ? trap() : fill(0, #p)

    block fill(%i: I64, #p: Ptr<I32>):
        %done: Bool = %i.sge(%n)
        branch %done ? return(#p) : set_val(%i, #p)

    block set_val(%i: I64, #p: Ptr<I32>):
        #p[%i] = %i.to_i32()
        jump fill(%i.add(1), #p)

; the caller chooses the allocator
routine main() -> I32
    block entry():
        %heap: Allocator = make_heap_allocator()
        #alloc: Ptr<Allocator> = alloca<Allocator>([%heap])

        #data: Ptr<I32> = create_data(#alloc, 100)
        ; ... use
        free<I32>(#alloc, #data)
        return(0)
```

---

## C FFI Pattern

```disl
@[external("c"), callconv("c"), symbol("printf")]
routine c_printf_i(#fmt: Ptr<I8>, %x: I64) -> I32

@[external("c"), callconv("c"), symbol("fopen")]
routine c_fopen(#path: Ptr<I8>, #mode: Ptr<I8>) -> Ptr

@[external("c"), callconv("c"), symbol("fclose")]
routine c_fclose(#file: Ptr) -> CInt

routine main() -> I32
    block entry():
        c_printf_i("Hello, %lld!\n", 42)
        #f: Ptr = c_fopen("data.txt", "r")
        %f_null: Bool = #f.is_null()
        branch %f_null ? return(1) : opened(#f)

    block opened(#f: Ptr):
        ; ... file processing
        c_fclose(#f)
        return(0)
```

- Pointer parameters use `#`. An opaque C handle (`FILE*`) is the untyped `Ptr`.
- String literals passed to `Ptr<I8>` parameters are null-terminated static bytes.
- `%lld` matches `I64`.

---

## Loop Pattern Collection

### Check-first (while)

```disl
jump loop()

block loop():
    %cond: Bool = ...
    branch %cond ? body() : exit()

block body():
    ; process
    jump loop()
```

### Counted (for i)

```disl
; for (i = 0; i < n; i++) { body(i) }
jump loop(0)

block loop(%i: I64):
    %done: Bool = %i.sge(%n)
    branch %done ? exit() : body(%i)

block body(%i: I64):
    ; use %i
    jump loop(%i.add(1))
```

### Body-first (do-while)

```disl
jump body()

block body():
    ; process
    %again: Bool = ...
    branch %again ? body() : exit()
```

### Early Exit (break)

```disl
block loop(%i: I64):
    %found: Bool = ...
    branch %found ? return(%i) : next(%i)

block next(%i: I64):
    jump loop(%i.add(1))
```

For block naming, wrapper blocks, and when to name intermediates, see [Style Guide](Style-Guide).
