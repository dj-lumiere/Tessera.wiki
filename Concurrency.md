# Concurrency

> **Status: Draft (targeting v0.5).** Nothing on this page is implemented. v0.1 is single-threaded. This page records
> the intended direction so the v0.1 design doesn't close it off.

---

## Principles

Concurrency has to follow the same rule as the rest of Tessera: **if it exists at runtime, it's visible in the source.**

| Rejected              | Why                                                              |
|-----------------------|------------------------------------------------------------------|
| `async` / `await`     | Hides a compiler-generated state machine and its frame layout    |
| Closures              | Hide what is captured, and how                                   |
| Implicit lock guards  | Hide the unlock (the same reason `defer` is rejected)            |
| Compiler-checked `Send` / `Sync` | Not rejected in principle, but out of scope; race freedom is the user's responsibility, like bounds checks |

What Tessera already gets right:

- **No mutable globals.** File scope only has `preset`, so any state shared between threads has to be passed as a
  `#` pointer argument. Sharing is always visible in signatures.
- **Explicit allocators.** Giving each thread its own allocator (for example an arena) is the natural shape. Nothing
  implicitly funnels every thread into one global heap lock.

---

## Layering

| Layer                | Where        | Contents                                                     |
|----------------------|--------------|--------------------------------------------------------------|
| Language             | spec         | memory model; atomic intrinsics; choice value parameters       |
| Primitives           | stdlib (FFI) | `Atomic<T>`, `Thread`, `Mutex`, `Condvar`                    |
| I/O concurrency      | stdlib (FFI) | event loop (epoll / kqueue / IOCP), explicit state machines  |
| Optional             | stdlib       | stackful fibers                                              |

Only the first row changes the language. Everything else is ordinary Tessera over `@external("c")` and
`@external("llvm")`.

---

## Memory Model

Tessera adopts the LLVM memory model (equivalent to C++11):

- Atomic operations carry an explicit ordering: `Relaxed`, `Acquire`, `Release`, `AcqRel`, or `SeqCst`.
- A **data race** is two accesses to the same location from different threads, at least one a write, at least one
  non-atomic, and not ordered by happens-before. A data race is undefined behavior.
- The compiler doesn't detect data races. As with bounds and lifetimes, it's the user's responsibility (see
  [Memory Model → Safety Rules](Memory-Model#safety-rules)).
- `trap()` in any thread terminates the whole process.

---

## Atomics

### Intrinsics

Atomic instructions map 1:1 to LLVM through `@template`, like the rest of the prelude. The ordering has to appear in
the IR text, so it's a compile-time choice value parameter:

```tessera
choice Ordering: U32
    Relaxed : 0      // LLVM monotonic
    Acquire : 1
    Release : 2
    AcqRel  : 3
    SeqCst  : 4

@[external("llvm"), template("{result} = atomicrmw add ptr {#p}, {T} {%v} {O}")]
routine atomic_add<T, O>(#p: Ptr<T>, %v: T) -> T
require T: typename, O: Ordering

@[external("llvm"), template("{result} = load atomic {T}, ptr {#p} {O}, align {alignof T}")]
routine atomic_load<T, O>(#p: Ptr<T>) -> T
require T: typename, O: Ordering

@[external("llvm"), template("fence {O}")]
routine fence<O>() -> Void
require O: Ordering
```

This needs two language additions:

1. **Choice-typed value parameters.** `require O: Ordering`, extending the existing `require N: U64`.
2. **Choice-to-IR spelling in templates.** `{O}` must expand to `monotonic`, `acquire`, …, `seq_cst`. One option is an
   `@llvm("...")` attribute on each variant.

### `Atomic<T>`

User code works through a wrapper type, so an atomic location isn't accidentally accessed non-atomically through a
plain `load()`:

```tessera
record Atomic<T>
require T: typename
    value : T

routine Atomic<T>.load<O>(#self: Ptr<Self>) -> T

routine Atomic<T>.store<O>(#self: Ptr<Self>, %v: T) -> Void

routine Atomic<T>.fetch_add<O>(#self: Ptr<Self>, %v: T) -> T

routine Atomic<T>.compare_exchange<S, F>(#self: Ptr<Self>, %expected: T,
        %desired: T) -> Result<T, T>
```

```tessera
%old : S64 = #hits.fetch_add<Ordering.Relaxed>(1)
```

`compare_exchange` returns `Ok(previous)` on success and `Err(actual)` on failure, using the stdlib
[`Result`](Standard-Library#result-typesresulttess).

---

## Threads

Threads are created through FFI (`pthread_create`, or `CreateThread` under `@target(os: "windows")`). The entry
point uses the same manual-vtable shape as `Allocator`: a C-ABI `Callable` plus an opaque state pointer. Nothing is
captured implicitly, because the state record *is* the capture list.

```tessera
/// proposed API
routine Thread.spawn(
    %entry: Callable<@callconv("c"), (Addr,), Addr>,
    #arg:   Addr
) -> Result<Thread, ThreadError>

routine Thread.join(#self: Ptr<Self>) -> Result<Addr, ThreadError>
```

```tessera
record WorkerArgs
    queue : Ptr<WorkQueue>
    alloc : Ptr<Allocator>        // this worker's own allocator
    hits  : Ptr<Atomic<S64>>

@callconv("c")
routine worker_main(#raw: Addr) -> Addr
    block entry():
        #args : Ptr<WorkerArgs> = #raw.cast<WorkerArgs>()
        // ...
        return(null)
```

**Lifetime rule:** whatever `#arg` points to must outlive the thread. The usual shape is for the spawning routine to
own the argument records and `join` before releasing them.

---

## Mutex

```tessera
/// proposed API
routine Mutex.construct() -> Self

routine Mutex.lock(#self: Ptr<Self>) -> Void

routine Mutex.unlock(#self: Ptr<Self>) -> Void

routine Mutex.try_lock(#self: Ptr<Self>) -> Bool
```

There are no lock guards: `unlock` is an explicit call, like `free`. To keep it from being missed on an early exit,
route every path through one unlock block:

```tessera
routine Queue.push_locked(#self: Ptr<Self>, %job: Job) -> Result<Unit, QueueError>
    block entry():
        #m : Ptr<Mutex> = #self.lock
        #m.lock()
        %full : Bool = #self.is_full()
        branch %full ? unlock_with(Result<Unit, QueueError>.err(QueueError.Full)) : push()

    block push():
        #self.push_unchecked(%job)
        jump unlock_with(Result<Unit, QueueError>.ok(Unit.value()))

    block unlock_with(%r: Result<Unit, QueueError>):
        #m2 : Ptr<Mutex> = #self.lock
        #m2.unlock()
        return(%r)
```

(This example assumes block-call arguments may be pure expressions. See [Roadmap](Roadmap#open-questions) #12.)

---

## I/O Concurrency

For many connections on few threads (for example a web server), there are two stdlib-level approaches. Neither
needs `async`.

### 1. Event Loop + Explicit State Machines (primary)

This is the approach to try first. It needs no language change.

`async` compiles a function into a state machine. Tessera asks you to write that state machine, and it maps directly
onto what Tessera already has: states are blocks, and the frame is a record.

```tessera
choice ConnState: U32
    ReadHeader : 0
    ReadBody   : 1
    WriteReply : 2

record Conn
    state    : ConnState
    fd       : CInt
    body_len : S64            // a value that survives a suspension → explicit frame field
    buf      : List<Byte>

/// called by the event loop each time the fd is ready
routine Conn.step(#self: Ptr<Self>) -> Result<StepOutcome, IoError>
    block entry():
        %s : ConnState = #self.state.load()
        when %s:
            ConnState.ReadHeader -> read_header()
            ConnState.ReadBody   -> read_body()
            ConnState.WriteReply -> write_reply()
            _                    -> unreachable
    // each handler reads/writes without blocking, updates #self.state,
    // and returns StepOutcome.WouldBlock to suspend or StepOutcome.Done to close
```

Everything `async` would hide is on the page:
- what survives a suspension (the fields of `Conn`)
- where execution resumes (the `when`)
- where it suspends (`return`)
- the frame's size (`sizeof<Conn>()`)

The event loop itself is a plain loop over `epoll_wait` results that calls `step`.

**Cost:** every value that lives across a suspension has to be moved into the frame by hand.

### 2. Stackful Fibers (optional, later)

If state machines turn out to be too verbose in practice, the stdlib can add fibers. Each fiber has its own stack
(allocated through an explicit allocator), and a blocking-style call such as `#conn.read(#buf)` switches to another
fiber inside the call.

- Handler code stays straight-line.
- Suspension happens *inside a call*, as with a blocking syscall. Control flow within each routine stays explicit,
  and the stack's cost is visible at spawn.
- Costs:
  - an architecture-specific context switch (assembly under `@target`)
  - per-fiber stacks with guard pages
  - a C FFI call that blocks stalls the whole OS thread

---

## FFI Notes

- **`errno`** is thread-local. The stdlib needs an accessor (`__errno_location` on Linux, `_errno` on Windows) behind
  `@target`.
- **Handles:** `pthread_t` and `HANDLE` vary in width and type between platforms. Keep them as opaque storage inside
  `Thread`, not as `S64`.
- **Allocators:** `make_heap_allocator()` (libc malloc) is thread-safe. A custom allocator is thread-safe only if
  its callbacks are. Prefer one allocator per thread.

---

## Open Questions

1. How choice variants spell themselves in `@template` output (per-variant `@llvm("...")`?), and whether templates
   get layout variables such as `{alignof T}` (atomic load/store need an explicit `align`)
2. Whether choice-typed value parameters are allowed in general, or only for designated "IR spelling" choices
3. Whether `Atomic<T>` should hide its `value` field from a plain `load()` / `store()`, which would need some notion of field
   privacy that Tessera doesn't have
4. Whether `Callable` entry points should take `Ptr<T>` (typed state) instead of `Addr`, to avoid the cast in every
   entry routine
5. The fiber context-switch primitive: inline assembly (not in the language), a C shim, or LLVM coroutine intrinsics
