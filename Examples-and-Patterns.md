# Examples and Patterns

Short introductory programs live in `examples/` (start with its README), and larger ones in `playground/`. The
examples here are self-contained excerpts.

---

## Binary Search

```tessera
routine binary_search(%arr: Ptr<S32>, %length: U64, %target: S32) -> Option<U64>
    block entry():
        jump loop(0, %length)

    block loop(%lo: U64, %hi: U64):
        %done : Bool = %lo.ge(%hi)
        branch %done ? return(Option<U64>.Absent) : check(%lo, %hi)

    block check(%lo: U64, %hi: U64):
        %half : U64 = %hi.sub(%lo).div(2)
        %mid  : U64 = %lo.add(%half)
        %v    : S32 = %arr[%mid].load()
        when:
            %v.eq(%target) -> return(Option<U64>.Present(%mid))
            %v.lt(%target) -> loop(%mid.add(1), %hi)
            else           -> loop(%lo, %mid)
```

**Key patterns:**

- Loop state lives in block parameters (`%lo`, `%hi`).
- `when:` handles the three-way decision.
- Inline `return` covers both exits, so there are no wrapper blocks.

---

## Caesar Cipher

```tessera
/// %shift is in 0 ..< 26.
routine caesar_shift(%c: Byte, %shift: U8) -> Byte
    block entry():
        %is_upper : Bool = %c.ge(b'A').bitand(%c.le(b'Z'))
        branch %is_upper ? shift_it() : return(%c)

    block shift_it():
        %base    : U8   = b'A'.to_u8()
        %offset  : U8   = %c.to_u8().sub(%base)
        %shifted : U8   = %offset.add(%shift).rem(26)
        %new_c   : Byte = %shifted.add(%base).bits()
        return(%new_c)

routine caesar_encrypt(%text: Ptr<Byte>, %length: U64, %shift: U8, %out: Ptr<Byte>) -> Void
    block entry():
        jump loop(0)

    block loop(%i: U64):
        %done : Bool = %i.ge(%length)
        branch %done ? finish() : process(%i)

    block process(%i: U64):
        %c     : Byte = %text[%i].load()
        %new_c : Byte = caesar_shift(%c, %shift)
        %out[%i].store(%new_c)
        jump loop(%i.add(1))

    block finish():
        %out[%length].store(b'\0')
        return()
```

**Key patterns:**

- `Byte` compares directly with byte literals; arithmetic goes through `U8` (`%c.to_u8()`, then `.bits()` back).
- `%offset.add(%shift)` would panic past 255, which the `0 ..< 26` contract on `%shift` rules out.
- Routine parameters (`%shift`, `%length`, `%out`) are visible in every block.

---

## Dijkstra's Shortest Path

Condensed from `playground/dijkstra.tess`.

```tessera
record Edge
    to     : S64
    weight : S64

record DijkstraEntry
conform Priority<DijkstraEntry>
    dist : S64
    node : S64

/// lower distance = higher priority
routine DijkstraEntry.less(%a: Self, %b: Self) -> Bool
    block entry():
        %a_dist : S64  = %a.dist
        %b_dist : S64  = %b.dist
        %result : Bool = %a_dist.lt(%b_dist)
        return(%result)

/// %adj[u] is a heap-allocated List<Edge>; %dist has %n slots
routine dijkstra(
    %adj:    Ptr<List<Ptr<List<Edge>>>>,
    %n:      U64,
    %source: S64,
    %dist:   Ptr<S64>,
    %alloc:  Ptr<Allocator>
) -> Void
    block entry():
        %pq_val : PriorityQueue<DijkstraEntry> = .construct(%alloc)
        claim %pq : Ptr<PriorityQueue<DijkstraEntry>>
        %pq.store(%pq_val)
        jump fill_inf(0, %pq)

    block fill_inf(%i: U64, %pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %done : Bool = %i.ge(%n)
        branch %done ? seed(%pq) : write_inf(%i, %pq)

    block write_inf(%i: U64, %pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %dist[%i].store(S64.MAX)
        jump fill_inf(%i.add(1), %pq)

    block seed(%pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %dist[%source].store(0)
        %first : DijkstraEntry = DijkstraEntry { dist: 0, node: %source }
        %pq.push(%first)
        jump main_loop(%pq)

    block main_loop(%pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %empty : Bool = %pq.is_empty()
        branch %empty ? done(%pq) : dequeue(%pq)

    block dequeue(%pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %entry : DijkstraEntry = %pq.pop()
        %d     : S64           = %entry.dist
        %u     : S64           = %entry.node
        %best  : S64           = %dist[%u].load()
        %stale : Bool          = %d.gt(%best)
        // re-push instead of decrease-key leaves stale entries — skip them
        branch %stale ? main_loop(%pq) : scan(%u, %d, %pq)

    block scan(%u: S64, %d: S64, %pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %list : Ptr<List<Edge>> = %adj.get(%u)
        %len  : U64             = %list.length()
        jump edge_loop(0, %len, %d, %list, %pq)

    block edge_loop(%i: U64, %len: U64, %d: S64, %list: Ptr<List<Edge>>,
            %pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %done : Bool = %i.ge(%len)
        branch %done ? main_loop(%pq) : relax(%i, %len, %d, %list, %pq)

    block relax(%i: U64, %len: U64, %d: S64, %list: Ptr<List<Edge>>,
            %pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %edge     : Edge = %list.get(%i)
        %v        : S64  = %edge.to
        %w        : S64  = %edge.weight
        %new_dist : S64  = %d.add(%w)
        %best     : S64  = %dist[%v].load()
        %better   : Bool = %new_dist.lt(%best)
        branch %better ? improve(%i, %len, %d, %list, %pq, %v, %new_dist) \
                       : edge_loop(%i.add(1), %len, %d, %list, %pq)

    block improve(
        %i: U64, %len: U64, %d: S64,
        %list: Ptr<List<Edge>>,
        %pq:   Ptr<PriorityQueue<DijkstraEntry>>,
        %v: S64, %new_dist: S64
    ):
        %dist[%v].store(%new_dist)
        %entry : DijkstraEntry = DijkstraEntry { dist: %new_dist, node: %v }
        %pq.push(%entry)
        jump edge_loop(%i.add(1), %len, %d, %list, %pq)

    block done(%pq: Ptr<PriorityQueue<DijkstraEntry>>):
        %pq.destruct()
        return()
```

**Key patterns:**

- `Priority<T>` implemented by a plain `less` routine, with conformance declared on the record.
- The collection value goes into a stack slot (`claim`, then `.store(%pq_val)`) so its `%self` methods can be called.
- Stale entries are skipped by comparing distances before relaxing.
- Nested loops (queue drain, then edge scan) carry all their state in block parameters.
- Long parameter lists span lines inside `( )`, and a long `branch` uses `\`.

---

## Lazy Segment Tree Ops

`playground/segment_tree_lazy_iterative.tess` implements `LazySegmentTree<T, L>` generically over the
`LazySegmentOps<T, L>` concept. To use it for range add / range sum on `S64`, give `S64` the required routines:

```tessera
routine S64.combine(%self: Self, %right: Self) -> Self
    block entry():
        %sum : S64 = %self.add(%right)
        return(%sum)

routine S64.apply(%self: Self, %lazy: S64, %len: U64) -> Self
    block entry():
        %r : S64 = %self.add(%lazy.mul(%len.to_s64()))
        return(%r)

/// T.identity() and L.identity() both resolve here when T = L = S64
routine S64.identity() -> Self
    block entry():
        return(0)

routine S64.compose(%self: Self, %older: Self) -> Self
    block entry():
        %sum : S64 = %self.add(%older)
        return(%sum)

routine S64.is_identity_lazy(%self: Self) -> Bool
    block entry():
        %r : Bool = %self.eq(0)
        return(%r)

// usage
%tree_val : LazySegmentTree<S64, S64> = .construct(%n, %alloc)
```

A multi-type concept like this has no single `record … conform` site, so its conformance is a top-level declaration,
checked like any other (see [Algorithms and Concepts](Algorithms-and-Concepts#declaring-conformance)):

```tessera
conform LazySegmentOps<RangeSum, RangeAdd>
```

---

## Manual Union Pattern

Tessera has no `union` keyword. A record whose only field is a suitably aligned byte buffer gives the same layout, and
views are explicit pointer casts. From `playground/union_demo.tess`:

> The overlay is the right tool for C ABI unions. For a sum type in Tessera code, declare a
> [variant](Type-System#variant), which lays out its cases the same way and checks the case on every read (the stdlib
> [`Result<T, E>`](Standard-Library#result-typesresulttess) is one). `IntResult` below exists to show the mechanism.

```tessera
@aggregate
record UnionTwo<A, B>
require A: typename, B: typename
    @aligned(max(alignof<A>(), alignof<B>()))
    storage : Array<Byte, max(sizeof<A>(), sizeof<B>())>

choice IntResultTag: U32
    Ok  : 0
    Err : 1

record IntResult
    tag     : IntResultTag
    payload : UnionTwo<S64, S32>

routine IntResult.Failure(%code: S32) -> Self
    block entry():
        claim %payload_buf : Ptr<UnionTwo<S64, S32>>
        %payload_buf.zeroinit(1)  // the S32 view covers only 4 of 8 bytes
        %err_view : Ptr<S32> = %payload_buf.cast<S32>()
        %err_view.store(%code)
        %payload : UnionTwo<S64, S32> = %payload_buf.load()
        %r       : Self               = Self { tag: IntResultTag.Err, payload: %payload }
        return(%r)

routine IntResult.print(%self: Ptr<Self>) -> Void
    block entry():
        %tag : IntResultTag = %self.tag.load()
        when %tag:
            IntResultTag.Ok  -> print_ok()
            IntResultTag.Err -> print_err()
            else             -> unreachable

    block print_ok():
        %payload : Ptr<UnionTwo<S64, S32>> = %self.payload  // field address
        %ok_view : Ptr<S64>                = %payload.cast<S64>()
        %v       : S64                     = %ok_view.load()
        // ...
        return()

    block print_err():
        %payload  : Ptr<UnionTwo<S64, S32>> = %self.payload
        %err_view : Ptr<S32>                = %payload.cast<S32>()
        %code     : S32                     = %err_view.load()
        // ...
        return()
```

**Key patterns:**

- `sizeof`, `alignof`, and `max` size the storage at compile time.
- A pointer cast reinterprets the same bytes as a different type.
- A choice tag records which view is active. Checking it is the caller's job.
- Zero the storage before writing a view smaller than the union, so that loading the whole overlay never reads
  uninitialized bytes.
- Reading an overlay held as a value needs a stack slot (`claim` → cast → load). A variant makes the same trip, but
  only in a `when` arm, and at `-O` it disappears.

---

## Allocator Pattern

```tessera
routine create_data(%alloc: Ptr<Allocator>, %n: U64) -> Ptr<S32>
    block entry():
        %p      : Ptr<S32> = allocate<S32>(%alloc, %n)
        %failed : Bool     = %p.is_null()
        branch %failed ? trap() : fill(0, %p)

    block fill(%i: U64, %p: Ptr<S32>):
        %done : Bool = %i.ge(%n)
        branch %done ? return(%p) : set_val(%i, %p)

    block set_val(%i: U64, %p: Ptr<S32>):
        %p[%i].store(%i.to_s32())
        jump fill(%i.add(1), %p)

/// the caller chooses the allocator
routine main() -> S32
    block entry():
        %heap : Allocator = make_heap_allocator()
        claim %alloc : Ptr<Allocator>
        %alloc.store(%heap)

        %data : Ptr<S32> = create_data(%alloc, 100)
        // ... use
        %data.free(%alloc)
        return(0)
```

---

## C FFI Pattern

```tessera
@[external("c"), symbol("printf"), variadic]
routine c_printf(%fmt: Ptr<Byte>) -> S32

@[external("c"), symbol("fopen")]
routine c_fopen(%path: Ptr<Byte>, %mode: Ptr<Byte>) -> Addr

@[external("c"), symbol("fclose")]
routine c_fclose(%file: Addr) -> CInt

routine main() -> S32
    block entry():
        c_printf("Hello, %lld!\n", 42)
        %f      : Addr = c_fopen("data.txt", "r")
        %f_null : Bool = %f.is_null()
        branch %f_null ? return(1) : opened(%f)

    block opened(%f: Addr):
        // ... file processing
        c_fclose(%f)
        return(0)
```

- A pointer parameter is a `Ptr<T>`. An opaque C handle (`FILE*`) is an `Addr`.
- String literals passed to `Ptr<Byte>` parameters are null-terminated static bytes.
- `%lld` matches `S64`.

---

## Loop Pattern Collection

### Check-first (while)

```tessera
jump loop()

block loop():
    %cond : Bool = ...
    branch %cond ? body() : exit()

block body():
    // process
    jump loop()
```

### Counted (for i)

```tessera
// for (i = 0; i < n; i++) { body(i) }
jump loop(0)

block loop(%i: U64):
    %done : Bool = %i.ge(%n)
    branch %done ? exit() : body(%i)

block body(%i: U64):
    // use %i
    jump loop(%i.add(1))
```

### Body-first (do-while)

```tessera
jump body()

block body():
    // process
    %again : Bool = ...
    branch %again ? body() : exit()
```

### Early Exit (break)

```tessera
block loop(%i: U64):
    %found : Bool = ...
    branch %found ? return(%i) : next(%i)

block next(%i: U64):
    jump loop(%i.add(1))
```

For block naming, wrapper blocks, and when to name intermediates, see [Style Guide](Style-Guide).
