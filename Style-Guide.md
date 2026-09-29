# Style Guide

These are conventions, not rules the compiler enforces. The stdlib follows them. In Tessera, readability comes from
how code is decomposed into blocks and named values, not from syntax sugar.

---

## Blocks

- **One block, one purpose:** entry/setup, loop header, loop body, a single decision, or exit.
- **Name blocks by what happens there:** `grow`, `install`, `scan`, `sift_up`, `copy_back`. Avoid `bb1` / `then2`.
- **Pass exactly what the next block needs.** Every block argument is a visible dependency. If a list of arguments
  keeps getting longer, the routine probably wants splitting.
- **Split long routines into helper routines** instead of growing one giant block graph. `List<T>.sort` delegates
  to `sort_insertion` / `sort_merge` / `sort_merge_pass`.

### Don't Wrap a Bare `return`

A block whose only statement is `return` adds indirection without meaning. Use the inline terminator:

```tessera
// avoid
branch %done ? finish(%result) : continue(%i)

block finish(%v: T):
    return(%v)

// prefer
branch %done ? return(%result) : continue(%i)
```

The same goes for unconditional jumps: write `return(%result)`, not `jump done(%result)`.

### Guard with Inline `trap()`

Contract checks read best as a one-line guard followed by the real work:

```tessera
%in_bounds: Bool = %index.ge(0).bitand(%index.lt(%length))
branch %in_bounds ? load(%index) : trap()
```

---

## Naming Values

- Name a value for what it means, not how it was computed: `%in_bounds`, `%new_capacity`, `%stale`, not `%t1`,
  `%cmp2`.
- Boolean names read as predicates: `%done`, `%empty`, `%found`, `%is_neg`, `%has_a`.
- Reloading the same field in each block under the same name (`#data: Ptr<T> = #self.data.load()`) is normal. Each block
  is its own scope.

---

## Chaining and Inlining

Operations, loads included, may be chained or inlined when the intermediate has no name worth keeping:

```tessera
// chained — the intermediate is anonymous
%is_right: Bool = %node.bitand(1).ne(0)
%right_child: S64 = %node.shl(1).bitor(1)

// inlined argument — a mechanical rename
jump loop(%i.add(1), %acc)
jump shift_children(%i.sub(1), #left, #right, %mid)

// inlined store value
#self.length.store(%length.sub(1))
```

Name the intermediate when the name adds meaning:

```tessera
%sum:    S64 = %a.add(%b)
%result: S64 = %sum.mul(%c)
```

Limits:

- **One level of argument nesting.** An operation inside an operation inside an argument should be written out.
- **Keep lines under about 100 characters.**

A typewise call whose type is written on the same line drops the repeat: `%none: Option<T> = .absent()`, not
`Option<T>.absent()`. Keep the type when it isn't visible nearby, as at the head of a chain.

---

## Guards

A check that leaves on one side goes on with `continue` on the other, instead of opening a block that only receives
the values the rest needs:

```tessera
        #copy   : Ptr<Byte> = alloc<Byte>(#alloc, %length.add(1))
        %failed : Bool      = #copy.is_null()
        branch %failed ? panic(TrapCode.AllocFailed) : continue
        copy<Byte>(#copy, %self.data, %length)
```

Start a new block when the rest has a purpose of its own that a name should say, or when more than one edge leads
to it.

## Folding a Body into the Arm

A block that only computes the next values and jumps can fold into the arm that reaches it. Arm arguments are
evaluated only when that arm is taken, so the fold runs nothing the block didn't:

```tessera
// before
    block loop(%i: U64, %acc: U64):
        %done : Bool = %i.ge(%n)
        branch %done ? return(%acc) : body(%i, %acc)

    block body(%i: U64, %acc: U64):
        %next_acc : U64 = %acc.add(%i)
        jump loop(%i.add(1), %next_acc)

// after
    block loop(%i: U64, %acc: U64):
        %done : Bool = %i.ge(%n)
        branch %done ? return(%acc) : loop(%i.add(1), %acc.add(%i))
```

Don't move the computation above the `branch` instead: it would run on the last iteration too, where `%acc.add(%i)`
may overflow or a load may read past the end.

Fold when all of these hold, and keep the block otherwise:

- one edge leads into the block;
- each computed value is used once, as a whole argument, in the order it was computed;
- each computation is one operation (or a chain) on values the block received, within the nesting and line-length
  limits;
- the value's name doesn't carry meaning the reader needs.

## Formatting

`tessera fmt <files or directories>` lays source out this way, and `tessera fmt --check` lists the files it would
change. It works line by line, so it keeps comments and line breaks, and formatting twice changes nothing.

- **Indentation** is 4 spaces per level.
- **Blank lines:** one between blocks, and one between a routine and the next routine or top-level comment. The first
  block follows its routine header directly.
- **Doc comments** sit directly on what they document, above its attributes: doc comment, then `@attributes`, then
  the declaration.
- **Section comments** (a top-level comment group with a `// --`, `// ==`, or `// ──` divider) have a blank line
  before and after. A plain `//` comment directly above a declaration stays on it.
- **Inline comments** sit exactly two spaces after their code. They are never aligned with each other.
- **`:`, `=`, and `->`** have one space on each side. Consecutive lines of one kind align them: bindings, claims
  (`claim #p : Ptr<T>`), record and choice fields, and `when` arms. A line of another kind ends the run.

  ```tessera
  #self.tail.store(#node)
  %len      : S64 = #self.length.load()
  %next_len : S64 = %len.add(1)
  #self.length.store(%next_len)
  ```

- **Line length** is at most 100 characters. A list that was broken over lines is joined back first, and a line
  that is still longer breaks after the commas of its first bracketed list, continuing 8 spaces further in, so a
  statement takes the fewest lines that fit. A line with no comma to break at (a long chain, a long string) stays
  whole, and a list with a comment inside stays as written.
- **`Self`.** Once a routine has declared its owner type, the rest of the routine writes it `Self`: after the header
  for a concrete owner (`routine List<T>.push(#self: Ptr<Self>, %value: T)`, and `List<T>` in the body is `Self`),
  after the `require` line for a type parameter (`routine T.trunc<U>(%self: T) -> U` keeps its header, and its body
  writes `trunc<Self, U>`). `require` lines name their types. Only the exact owner becomes `Self`: `List<U>` in a
  `List<T>` routine stays.

  ```tessera
  jump rehash(%i.add(1), #old_keys, #old_hashes, #old_entry_states, #old_slots, %old_count,
          #alloc)
  ```

Routine and block parameter lists keep `%name: T` without the aligned spacing, since they're written on one line.

---

## Declarations

- A conversion is named `to_<type>` (`to_s64`, `to_ptr`, `to_string`), never `as_<type>`.

- A type that acquires memory or another resource has a constructor named `construct` (a typewise routine returning
  `Self`, or a `#self` routine that initializes in place for a large type) and a destructor named `destruct`
  (`#self`, releases everything and leaves the value empty). Other factories are named for what they make
  (`FdWriter.stdout()`, `String.from_ptr`). Tessera never calls `destruct` for you.

- Put `conform` / `require` at column 0, directly under the header.
- Use `Self` inside type-associated routines rather than repeating `List<T>`.
- Section stdlib-style files with a `// -- title ---` rule, and start each file with a header comment that explains
  the type's invariants and layout.
- Document declarations with `///` Markdown doc comments directly above them; use `//` for everything else.
