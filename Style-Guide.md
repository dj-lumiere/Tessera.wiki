# Style Guide

These are conventions, not rules the compiler enforces. The stdlib follows them. In Tessera, readability comes from
**how code is decomposed into blocks and named values**, not from syntax sugar.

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

- Name a value for **what it means**, not how it was computed: `%in_bounds`, `%new_capacity`, `%stale`, not `%t1`,
  `%cmp2`.
- Boolean names read as predicates: `%done`, `%empty`, `%found`, `%is_neg`, `%has_a`.
- Reloading the same field in each block under the same name (`#data: Ptr<T> = #self.data.load()`) is normal. Each block
  is its own scope.

---

## Chaining and Inlining

Operations, loads included, may be chained or inlined when the intermediate **has no name worth keeping**:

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

A typewise call whose type is written on the same line drops the repeat: `%none: Option<T> = .none()`, not
`Option<T>.none()`. Keep the type when it isn't visible nearby, as at the head of a chain.

---

## Alignment

Aligning the `:` / `=` columns of a run of related bindings is common in the stdlib and encouraged:

```tessera
%a_dist: S64  = %a.dist
%b_dist: S64  = %b.dist
%result: Bool = %a_dist.lt(%b_dist)
```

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
