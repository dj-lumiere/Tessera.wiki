# Control Flow

Control flow in Tessera is completely explicit: no hidden jumps, no implicit loops.

---

## Block

All code lives inside a block.

```tessera
block name(%param: Type, ...):
    ; statements
    ; must end with a terminator
```

- Block parameters carry dataflow across blocks, replacing LLVM IR's phi nodes.
- A block with no parameters is written `block name():`.
- Each block ends with exactly one terminator.
- The first block of a routine is `entry`, and it has no parameters.

```tessera
routine example(%n: I32) -> I32
    block entry():
        %doubled: I32 = %n.mul(2)
        return(%doubled)
```

---

## Visibility

Inside a block, you can refer to:

1. The **routine's parameters**, from any block
2. The block's **own parameters**
3. Values **defined earlier in the same block**

Nothing else is in scope. A value defined in one block reaches another block only as a block argument. This keeps
every cross-block dependency visible in the `jump` / `branch` that carries it:

```tessera
routine scale_all(#data: Ptr<I64>, %len: I64, %factor: I64) -> Void
    block entry():
        %limit: I64 = %len.sub(1)
        jump loop(0, %limit)                  ; %limit must be passed on

    block loop(%i: I64, %limit: I64):
        %done: Bool = %i.sgt(%limit)          ; %len, %factor, #data: routine params — visible here
        branch %done ? return() : body(%i, %limit)

    block body(%i: I64, %limit: I64):
        %x: I64 := #data[%i]
        #data[%i] = %x.mul(%factor)
        jump loop(%i.add(1), %limit)
```

Each block is also its own naming scope, so two blocks can define values with the same name (the stdlib reloads
`#data: Ptr<T> := #self.data` in each block that needs it).

---

## Terminators

Each block ends with exactly one of these.

| Terminator                   | Description            |
|------------------------------|------------------------|
| `jump target(args)`          | Unconditional branch   |
| `branch %cond ? then : else` | Two-way branch         |
| `select: ...`                | Multi-condition branch |
| `switch %val: ...`           | Value-based jump table |
| `return([value])`            | Routine return         |
| `unreachable`                | Mark unreachable       |

A call to a `@noreturn` routine (such as `trap()`) can also end a block.

---

## jump

An unconditional branch to a block.

```tessera
jump loop(0, 100)          ; with arguments
jump exit()                ; no arguments
```

---

## branch

A two-way branch: jumps to one of two targets based on a `Bool`.

```tessera
branch %cond ? then_target(args) : else_target(args)
```

```tessera
branch %is_done ? exit() : continue(%i)
```

### Inline Terminators

Each target can be an inline terminator instead of a block call, which saves a block for common patterns such as
bounds checks, null checks, and early returns.

```tessera
; @noreturn routine call
branch %is_valid ? process() : trap()

; inline unreachable
branch %known_true ? continue() : unreachable

; inline return
branch %is_error ? return(-1) : do_work()
branch %is_done ? return(%result) : continue(%i)
branch %enough ? return() : grow(%capacity)
```

---

## select

A multi-way branch on boolean expressions. Conditions are evaluated in order, and control goes to the first true
one.

```tessera
select:
    condition -> target()
    condition -> target()
    _ -> default()
```

```tessera
select:
    is_digit(%c) -> read_num()
    %c.eq(b'+') -> handle_plus()
    %c.eq(b'-') -> handle_minus()
    _ -> default()
```

Inline terminators can be used in each arm:

```tessera
select:
    %ok -> continue()
    %is_overflow -> trap()
    _ -> return(-1)
```

- `_` is the default arm.

---

## switch

A jump table on value equality. It works naturally with choices.

```tessera
switch %value:
    literal -> target()
    literal -> target()
    _ -> default()
```

```tessera
switch %op:
    1 -> add_op()
    2 -> sub_op()
    3 -> mul_op()
    _ -> unknown_op()

; exhaustive — tells the compiler every case is handled
switch %tag:
    0 -> handle_zero()
    1 -> handle_one()
    _ -> unreachable
```

Inline terminators can be used:

```tessera
switch %kind:
    TokenKind.EOF -> return(0)
    TokenKind.NUMBER -> read_number()
    _ -> trap()
```

---

## return

Exits the routine.

```tessera
return(%result)    ; return a value
return(0)          ; literals are fine
return()           ; Void
```

---

## unreachable

Marks a point as unreachable. It informs the optimizer and generates no code.

```tessera
; standalone (block terminator)
block dead_code():
    unreachable

; inline (common usage)
switch %tag:
    ResultTag.Ok -> print_ok()
    ResultTag.Err -> print_err()
    _ -> unreachable
```

---

## trap()

An intentional crash. `trap` is a `@noreturn` routine in the prelude (lowered to `llvm.trap`), not a keyword.

```tessera
%bounds_ok: Bool = %i.ult(%len)
branch %bounds_ok ? access(%i) : trap()

select:
    %is_valid -> process()
    %is_overflow -> trap()
    _ -> handle_other()
```

`trap()` needs no runtime and prints nothing. For a crash that says why, use `panic`.

## panic

`panic(%code: TrapCode)` and `panic_msg(%code: TrapCode, %message: String)` (`stdlib/panic.tess`) are `@noreturn`
routines. They write one line to stderr and exit with status 101:

```
tessera: runtime error: index out of bounds
tessera: runtime error: index out of bounds: row 7 of 5        ; panic_msg
```

```tessera
branch %in_bounds ? load(%index) : panic(TrapCode.Bounds)
```

`TrapCode` is an `I8` choice. Codes 0–63 belong to the stdlib (`Bounds`, `Empty`, `MissingKey`, `UnwrapNone`,
`UnwrapErr`, `UnwrapOk`, `AllocFailed`, `InvalidArgument`, `Unreachable`, `AssertFailed`, `Overflow`, `DivByZero`);
programs can use 64 and up through `bitcast<I8, TrapCode>(…)`. There's no unwinding: a panic always ends the
program. Failures a caller should handle return `Result` or `Option` instead.

The stdlib panics on contract violations: out-of-bounds `get` / `set`, `pop` / `peek` on an empty collection,
`get` of a missing key, `unwrap` of the wrong variant, allocation failure, and arguments outside a routine's
domain (such as `clamp` with `min > max`).

---

## Value Select (ternary)

Selects a value rather than branching between blocks, so it generates branchless code.

```tessera
%result: T = %cond ? %a : %b
```

```tessera
%is_neg: Bool = %x.slt(0)
%neg_x:  I32  = 0.sub(%x)
%abs:    I32  = %is_neg ? %neg_x : %x

%gt:  Bool = %a.sgt(%b)
%max: I32  = %gt ? %a : %b

%sign: I32 = %is_neg ? -1 : 1
```

- The operands are already-computed values or literals. Compute both sides first; value select doesn't
  short-circuit.
- The optimizer may emit `cmov`.
- For a choice between side effects, use `branch`.

---

## Loop Patterns

Tessera has no `for` or `while` keywords. Loops are built from block parameters.

### Basic Loop

```tessera
; sum 0 to n
routine sum(%n: I64) -> I64
    block entry():
        jump loop(0, 0)

    block loop(%i: I64, %acc: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? return(%acc) : body(%i, %acc)

    block body(%i: I64, %acc: I64):
        %new_acc: I64 = %acc.add(%i)
        jump loop(%i.add(1), %new_acc)
```

### Array Traversal

```tessera
routine process_all(#arr: Ptr<I32>, %len: I64) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = %i.sge(%len)
        branch %done ? return() : process(%i)

    block process(%i: I64):
        %elem: I32 := #arr[%i]
        ; ... process
        jump loop(%i.add(1))
```

### Loop with Mutable State

Combine an `alloca` slot with a block-parameter loop. The slot's pointer is threaded through like any other
cross-block value:

```tessera
routine sum_slot(%n: I64) -> I64
    block entry():
        #total: Ptr<I64> = alloca<I64>([0])
        jump loop(0, #total)

    block loop(%i: I64, #total: Ptr<I64>):
        %done: Bool = %i.sge(%n)
        branch %done ? finish(#total) : update(%i, #total)

    block update(%i: I64, #total: Ptr<I64>):
        %cur: I64 := #total
        #total = %cur.add(%i)
        jump loop(%i.add(1), #total)

    block finish(#total: Ptr<I64>):
        %result: I64 := #total
        return(%result)
```

For a single accumulator, a block parameter (as in [Basic Loop](#basic-loop)) is simpler. Reach for a slot when
the state has to be addressed, for example when a callee writes through it.

---

## Nested Loops

```tessera
routine visit_grid(%rows: I64, %cols: I64) -> Void
    block entry():
        jump outer_loop(0)

    block outer_loop(%i: I64):
        %i_done: Bool = %i.sge(%rows)
        branch %i_done ? return() : inner_loop(%i, 0)

    block inner_loop(%i: I64, %j: I64):
        %j_done: Bool = %j.sge(%cols)
        branch %j_done ? outer_loop(%i.add(1)) : inner_body(%i, %j)

    block inner_body(%i: I64, %j: I64):
        ; ... process (%i, %j)
        jump inner_loop(%i, %j.add(1))
```

---

## Summary: Block Design Principles

- Each block has **one purpose**: initialization, loop header, loop body, or exit.
- Block parameters **carry all cross-block state**, replacing phi nodes.
- Terminators **name the next step explicitly**.
- Inline terminators **remove boilerplate for simple cases**.

For more on naming and decomposition, see [Style Guide](Style-Guide).
