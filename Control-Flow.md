# Control Flow

Control flow in Tessera is explicit: there are no hidden jumps and no implicit loops.

---

## Block

All code lives inside a block.

```tessera
block name(%param: Type, ...):
    // statements
    // must end with a terminator
```

- Block parameters carry dataflow across blocks, replacing LLVM IR's phi nodes.
- A block with no parameters is written `block name():`.
- Each block ends with exactly one terminator.
- The first block of a routine is `entry`, and it has no parameters. A routine without any blocks is a
  compile error unless it's [`@external`](Attributes#external).

```tessera
routine example(%n: S32) -> S32
    block entry():
        %doubled : S32 = %n.mul(2)
        return(%doubled)
```

---

## Visibility

Inside a block, you can refer to:

1. The routine's parameters, from any block
2. The block's own parameters
3. Values defined earlier in the same block

Nothing else is in scope. A value defined in one block reaches another block only as a block argument. This keeps
every cross-block dependency visible in the `jump` / `branch` that carries it:

```tessera
/// scales the first half of the data
routine scale_half(%data: Ptr<S64>, %len: U64, %factor: S64) -> Void
    block entry():
        %limit : U64 = %len.div(2)
        jump loop(0, %limit)  // %limit must be passed on

    block loop(%i: U64, %limit: U64):
        %done : Bool = %i.ge(%limit)  // %len, %factor, %data: routine params — visible here
        branch %done ? return() : body(%i, %limit)

    block body(%i: U64, %limit: U64):
        %x : S64 = %data[%i].load()
        %data[%i].store(%x.mul(%factor))
        jump loop(%i.add(1), %limit)
```

Each block is also its own naming scope, so two blocks can define values with the same name (the stdlib reloads
`%data: Ptr<T> = %self.data.load()` in each block that needs it).

---

## Terminators

Each block ends with exactly one of these.

| Terminator                   | Description            |
|------------------------------|------------------------|
| `jump target(args)`          | Unconditional branch   |
| `branch %cond ? then : else` | Two-way branch         |
| `when: ...`                  | First condition that holds |
| `when %val: ...`             | Match one value        |
| `return([value])`            | Routine return         |
| `unreachable`                | Mark unreachable       |

A call to a `@noreturn` routine (such as `trap()`) can also end a block.

---

## jump

An unconditional branch to a block.

```tessera
jump loop(0, 100)  // with arguments
jump exit()  // no arguments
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
// @noreturn routine call
branch %is_valid ? process() : trap()

// inline unreachable
branch %known_true ? continue() : unreachable

// inline return
branch %is_error ? return(-1) : do_work()
branch %is_done ? return(%result) : continue(%i)
branch %enough ? return() : grow(%capacity)
```

---

## when

`when` is the multi-way branch, in two forms. Without a value, each arm has a condition; with a value, each arm has
a constant to compare it with. `else` is the default arm.

### Conditions: `when:`

Conditions are evaluated in order, and control goes to the first one that holds. A condition after it isn't
evaluated, so an arm can rely on the ones before it having failed (`%d.eq(0)` before `%n.div(%d)`).

```tessera
when:
    condition -> target()
    condition -> target()
    else      -> default()
```

```tessera
when:
    is_digit(%c) -> read_num()
    %c.eq(b'+')  -> handle_plus()
    %c.eq(b'-')  -> handle_minus()
    else         -> default()
```

Inline terminators can be used in each arm:

```tessera
when:
    %ok          -> continue()
    %is_overflow -> trap()
    else         -> return(-1)
```

Block arguments and the returned value of an arm may be expressions, and they're evaluated only when that arm is
taken:

```tessera
branch %found ? return(%index.to_s32()) : search(%i.add(1))
```

An arm can't be an ordinary routine call by itself; only a `@noreturn` call such as `trap()` ends an arm.

### One value: `when %v:`

Compares one value with constants: integer literals, presets, `Byte` or `Char` literals, or choice members. It
lowers to an LLVM `switch` (a jump table or a binary search), and a choice `when` without `else` must list every member,
so adding a member makes each such `when` an error until it's handled. An integer `when %v:` needs an `else` arm.

An arm may list several values, and a value may appear in only one arm. There are no range patterns: test a range in
the condition form with `between` / `in_range`.

```tessera
when %c:
    b'+', b'-'         -> sign(%c)
    b' ', b'\t', b'\n' -> skip()
    else               -> continue
when:
    %c.between(b'0', b'9') -> digit(%c)
    else                   -> other(%c)
```

```tessera
when %value:
    literal -> target()
    literal -> target()
    else    -> default()
```

```tessera
when %op:
    1 -> add_op()
    2 -> sub_op()
    3 -> mul_op()
    else -> unknown_op()

// exhaustive — tells the compiler every case is handled
when %tag:
    0 -> handle_zero()
    1 -> handle_one()
    else -> unreachable
```

Inline terminators can be used:

```tessera
when %kind:
    TokenKind.EOF    -> return(0)
    TokenKind.NUMBER -> read_number()
    else             -> trap()
```

### Variants

A `when` on a [variant](Type-System#variant) matches its cases. `Case(%name)` binds the case's payload, and the name is
visible in that arm's target only; `Case` alone matches without reading the payload. Payload-less matches may share an
arm; an arm that binds matches one case. Without `else`, every case must be listed.

```tessera
    block next(%iter: Ptr<ListIter<S64>>, %total: S64):
        %item : Option<S64> = %iter.next()
        when %item:
            .Present(%value) -> next(%iter, %total.add(%value))
            .Absent          -> return(%total)
```

The cases can be written with the variant's name (`Option.Present(%value)`) or, as above, with a leading `.`. The
switch reads the tag with `extractvalue`; an arm that binds reads the payload from a stack copy of the value (see
[Type System → Variant](Type-System#variant) for the cost).

---

## continue

`continue` is an arm of `branch` or `when` that goes on with the next line of the same block. The other arms leave
(return, panic, jump elsewhere), and the lines after the guard still see every value above it, so a check doesn't need a
new block and a list of block arguments:

```tessera
    block narrow(%lo: U64, %hi: U64):
        %empty : Bool = %lo.ge(%hi)
        branch %empty ? return(.Absent) : continue
        %mid   : U64 = %lo.add(%hi.sub(%lo).div(2))
        %value : S64 = %data[%mid].load()
        ...
```

- A `when` arm can continue too (`else -> continue`); a `when`'s arms are the lines with `->`, so the first line without
  one follows it.
- A block still ends with a terminator, so a guard with `continue` needs lines after it.
- `continue` doesn't mean "next iteration" as in C: a loop is a block that jumps to itself, and the next iteration is
  `jump loop(...)`.

---

## return

Exits the routine.

```tessera
return(%result)  // return a value
return(0)  // literals are fine
return()  // Void
```

---

## unreachable

Marks a point as unreachable. It informs the optimizer and generates no code.

```tessera
// standalone (block terminator)
block dead_code():
    unreachable

// inline (common usage)
when %tag:
    ResultTag.Ok  -> print_ok()
    ResultTag.Err -> print_err()
    else          -> unreachable
```

---

## trap()

An intentional crash. `trap` is a `@noreturn` routine in the prelude (lowered to `llvm.trap`), not a keyword.

```tessera
%bounds_ok : Bool = %i.lt(%len)
branch %bounds_ok ? access(%i) : trap()

when:
    %is_valid    -> process()
    %is_overflow -> trap()
    else         -> handle_other()
```

`trap()` needs no runtime and prints nothing. For a crash that says why, use `panic`.

## panic

`panic(%code: TrapCode)` and `panic_msg(%code: TrapCode, %message: String)` (`stdlib/panic.tess`) are `@noreturn`
routines. They write one line to stderr and exit with status 101, as Rust does, so a panic is told apart from a
program that returns 1 (POSIX keeps only the low 8 bits, and 64 to 78, 126, 127, and 128 and up already mean
something):

```
tessera: runtime error: index out of bounds
tessera: runtime error: index out of bounds: row 7 of 5        ; panic_msg
```

```tessera
branch %in_bounds ? load(%index) : panic(TrapCode.Bounds)
```

`TrapCode` is a `U8` choice. Codes 0 through 63 belong to the stdlib (`Bounds`, `Empty`, `MissingKey`, `UnwrapAbsent`,
`UnwrapFailure`, `UnwrapSuccess`, `AllocFailed`, `InvalidArgument`, `Unreachable`, `AssertFailed`, `Overflow`, `DivByZero`);
programs can use 64 and up through `bitcast<U8, TrapCode>(…)`. There's no unwinding: a panic always ends the
program. Failures a caller should handle return `Result` or `Option` instead.

The stdlib panics on contract violations: out-of-bounds `get` / `set`, `pop` / `peek` on an empty collection,
`get` of a missing key, `unwrap` of the wrong variant, allocation failure, and arguments outside a routine's
domain (such as `clamp` with `min > max`).

---

## Value Select (ternary)

Selects a value rather than branching between blocks, so it generates branchless code.

```tessera
%result : T = %cond ? %a : %b
```

```tessera
%is_neg : Bool = %x.lt(0)
%neg_x  : S32  = 0.sub(%x)
%abs    : S32  = %is_neg ? %neg_x : %x

%gt  : Bool = %a.gt(%b)
%max : S32  = %gt ? %a : %b

%sign : S32 = %is_neg ? -1 : 1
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
/// sum 0 to n
routine sum(%n: U64) -> U64
    block entry():
        jump loop(0, 0)

    block loop(%i: U64, %acc: U64):
        %done : Bool = %i.ge(%n)
        branch %done ? return(%acc) : loop(%i.add(1), %acc.add(%i))
```

### Array Traversal

```tessera
routine process_all(%arr: Ptr<S32>, %len: U64) -> Void
    block entry():
        jump loop(0)

    block loop(%i: U64):
        %done : Bool = %i.ge(%len)
        branch %done ? return() : process(%i)

    block process(%i: U64):
        %elem : S32 = %arr[%i].load()
        // ... process
        jump loop(%i.add(1))
```

### Loop with Mutable State

Combine a claimed slot with a block-parameter loop. The slot's pointer is threaded through like any other
cross-block value:

```tessera
routine sum_slot(%n: U64) -> U64
    block entry():
        claim %total : Ptr<U64>
        %total.store(0)
        jump loop(0, %total)

    block loop(%i: U64, %total: Ptr<U64>):
        %done : Bool = %i.ge(%n)
        branch %done ? finish(%total) : update(%i, %total)

    block update(%i: U64, %total: Ptr<U64>):
        %cur : U64 = %total.load()
        %total.store(%cur.add(%i))
        jump loop(%i.add(1), %total)

    block finish(%total: Ptr<U64>):
        %result : U64 = %total.load()
        return(%result)
```

For a single accumulator, a block parameter (as in [Basic Loop](#basic-loop)) is simpler. Reach for a slot when
the state has to be addressed, for example when a callee writes through it.

---

## Nested Loops

```tessera
routine visit_grid(%rows: U64, %cols: U64) -> Void
    block entry():
        jump outer_loop(0)

    block outer_loop(%i: U64):
        %i_done : Bool = %i.ge(%rows)
        branch %i_done ? return() : inner_loop(%i, 0)

    block inner_loop(%i: U64, %j: U64):
        %j_done : Bool = %j.ge(%cols)
        branch %j_done ? outer_loop(%i.add(1)) : inner_body(%i, %j)

    block inner_body(%i: U64, %j: U64):
        // ... process (%i, %j)
        jump inner_loop(%i, %j.add(1))
```

---

## Summary: Block Design Principles

- Each block has one purpose: initialization, loop header, loop body, or exit.
- Block parameters carry all cross-block state, replacing phi nodes.
- Terminators name the next step explicitly.
- Inline terminators remove boilerplate for simple cases.

For more on naming and decomposition, see [Style Guide](Style-Guide).
