# Control Flow

Disl's control flow is completely explicit. No hidden jumps, no implicit loops.

---

## Block

All code lives inside a block.

```disl
block name(%param: Type, ...):
    ; statements
    ; must end with a terminator
```

- Block parameters handle cross-block dataflow — replacing LLVM IR's phi nodes
- Empty parameters: `block name():`
- Indentation: 4 spaces (convention, not syntax)
- Each block must end with a terminator

```disl
routine example(%n: I32) -> I32
    block entry():           ; always starts with entry
        %doubled: I32 = %n * 2
        return(%doubled)
```

---

## Terminator List

Each block must end with exactly one of these.

| Terminator                   | Description            |
|------------------------------|------------------------|
| `jump target(args)`          | Unconditional branch   |
| `branch %cond ? then : else` | Two-way branch         |
| `select: ...`                | Multi-condition branch |
| `switch %val: ...`     | Value-based jump table |
| `return([value])`            | Function return        |
| `unreachable`                | Mark unreachable       |

---

## jump

Unconditional branch — always a block call.

```disl
jump loop(0, 100)          ; with arguments
jump exit()                ; no arguments
```

---

## branch

Two-way branch — jumps to one of two blocks based on a condition.

```disl
branch %cond ? then_target : else_target
```

```disl
branch %is_done ? exit() : continue(%i)
```

### Inline Terminator

You can use an inline terminator instead of a block call at each target site. This avoids creating a separate block for
common patterns (bounds check, null check, early return).

```disl
; @noreturn routine call
branch %is_valid ? process() : trap()

; inline unreachable
branch %known_true ? continue() : unreachable

; inline return
branch %is_error ? return(-1) : do_work()
branch %is_done ? return(%result) : continue(%i)
```

---

## select

Multi-way branch on boolean expressions — cascade evaluation.

```disl
select:
    condition -> target()
    condition -> target()
    _ -> default()
```

```disl
select:
    is_digit(%c) -> read_num()
    %c == '+' -> handle_plus()
    %c == '-' -> handle_minus()
    _ -> default()
```

Inline terminators can be used at each branch:

```disl
select:
    %ok -> continue()
    %is_overflow -> trap()
    _ -> return(-1)
```

- `_` — default (wildcard)
- Evaluated in order (branches at first true condition)

---

## switch

Jump table based on value equality — works naturally with enums.

```disl
switch %value:
    literal -> target()
    literal -> target()
    _ -> default()
```

```disl
switch %op:
    1 -> add_op()
    2 -> sub_op()
    3 -> mul_op()
    _ -> unknown_op()

; exhaustive — tells the compiler all cases are handled
switch %tag:
    0 -> handle_zero()
    1 -> handle_one()
    _ -> unreachable
```

Inline terminators can be used:

```disl
switch %kind:
    TokenKind.EOF -> handle_eof()
    TokenKind.NUMBER -> return(parse_number())
    _ -> trap()
```

---

## return

Function exit.

```disl
return(%result)    ; return a value
return()           ; return Void
```

---

## unreachable

Mark unreachable — informs the optimizer. Generates no code.

```disl
; standalone (block terminator)
block dead_code():
    unreachable

; inline (common usage)
select:
    %tag == 1 -> handle_a()
    %tag == 2 -> handle_b()
    _ -> unreachable

branch %known_true ? continue() : unreachable
```

---

## trap()

Intentional crash — a `@noreturn` routine in the prelude (lowered to `llvm.trap`).
It is a function, not a keyword.

```disl
; standalone
block abort_block():
    trap()

; inline (common usage)
%bounds_ok: Bool = ult(%i, %len)
branch %bounds_ok ? continue() : trap()

select:
    %is_valid -> process()
    %is_overflow -> trap()
    _ -> handle_other()
```

---

## Value Select (ternary)

Value selection, not block branching — generates branchless code.

```disl
%result: T = %cond ? %a : %b
```

```disl
%abs: I32 = slt(%x, 0) ? neg(%x) : %x
%max: I32 = sgt(%a, %b) ? %a : %b
%sign: I32 = slt(%x, 0) ? -1 : 1
```

- **Both expressions are evaluated** (not short-circuit)
- Optimizer may generate `cmov`
- Not recommended for calls with side effects

---

## Loop Patterns

Disl has no `for` or `while` keywords. Loops are implemented with block parameters.

### Basic Loop

```disl
; sum 0 to n
routine sum(%n: I64) -> I64
    block entry():
        jump loop(0, 0)

    block loop(%i: I64, %acc: I64):
        %done: Bool = sge(%i, %n)
        branch %done ? finish(%acc) : body(%i, %acc)

    block body(%i: I64, %acc: I64):
        %new_acc: I64 = %acc + %i
        %next_i: I64 = %i + 1
        jump loop(%next_i, %new_acc)

    block finish(%result: I64):
        return(%result)
```

### Array Traversal

```disl
block entry():
    jump loop(0)

block loop(%i: I64):
    %done: Bool = sge(%i, %len)
    branch %done ? exit() : process(%i)

block process(%i: I64):
    %elem: I32 := #arr[%i]
    ; ... process
    %next: I64 = %i + 1
    jump loop(%next)

block exit():
    return()
```

### Loop with Mutable State

```disl
; combine alloca stack variable with block parameter loop
#total: Ptr<I64> = alloca<I64>
#total = 0
jump loop(0)

block loop(%i: I64):
    %done: Bool = sge(%i, %n)
    branch %done ? exit() : update(%i)

block update(%i: I64):
    %cur: I64 := #total
    #total = %cur + %i
    jump loop(%i + 1)
```

---

## Nested Loops

```disl
block outer_loop(%i: I64):
    %i_done: Bool = sge(%i, %rows)
    branch %i_done ? outer_exit() : inner_start(%i)

block inner_start(%i: I64):
    jump inner_loop(%i, 0)

block inner_loop(%i: I64, %j: I64):
    %j_done: Bool = sge(%j, %cols)
    branch %j_done ? next_row(%i) : inner_body(%i, %j)

block inner_body(%i: I64, %j: I64):
    ; ... process
    %next_j: I64 = %j + 1
    jump inner_loop(%i, %next_j)

block next_row(%i: I64):
    %next_i: I64 = %i + 1
    jump outer_loop(%next_i)
```

---

## Summary: Block Design Principles

- Each block has **one purpose** (initialization, loop header, loop body, exit)
- Block parameters handle **state passing** — replacing phi nodes
- Terminators **express the next flow clearly**
- Inline terminators **eliminate boilerplate for simple cases**
