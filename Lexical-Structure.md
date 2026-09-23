# Lexical Structure

The surface syntax of a Disl source file (`.disl`).

---

## Comments

`;` starts a comment that runs to the end of the line.

```disl
; full-line comment
%x: I64 = 42   ; trailing comment
```

There are no block comments.

---

## Keywords (19)

| Group        | Keywords                                                                                |
|--------------|-----------------------------------------------------------------------------------------|
| Declarations | `routine`, `block`, `struct`, `enum`, `const`, `concept`, `conform`, `require`, `typename` |
| Terminators  | `jump`, `branch`, `select`, `switch`, `return`, `unreachable`                           |
| Memory       | `alloca`                                                                                |
| Literals     | `true`, `false`, `null`                                                                 |

Contextual names that are not keywords:

- `Self` — the owning type inside a type-associated routine or concept (see [Type System](Type-System#self))
- `_` — the default arm of `select` / `switch`
- `trap` — an ordinary `@noreturn` routine in the prelude

---

## Sigils

| Sigil | Marks                                            | Example                      |
|-------|--------------------------------------------------|------------------------------|
| `%`   | non-pointer SSA value (params, bindings)         | `%count: I64`                |
| `#`   | pointer-typed SSA value (`Ptr<T>` / `Ptr`)      | `#list: Ptr<List<I32>>`      |
| `@`   | attribute                                        | `@noreturn`                  |

The sigil is determined by the type: a `Ptr` value **must** use `#`, every other value **must** use `%`.
Types, routines, blocks, fields, and consts carry no sigil.

---

## Punctuation

| Token | Meaning                                                   |
|-------|-----------------------------------------------------------|
| `:`   | type annotation, block/arm header, struct literal field   |
| `=`   | binding (with a type annotation) or store (without one)   |
| `:=`  | load                                                      |
| `->`  | return type; `select` / `switch` arm target               |
| `? :` | `branch` targets; value select                            |
| `.`   | namespace, method call, field access                      |
| `< >` | generic arguments                                         |
| `[ ]` | index; array literal                                      |
| `{ }` | struct literal                                            |

There are no operators — see [Operations](Operations).

---

## Identifiers and Naming

Identifiers are ASCII letters, digits, and `_`, not starting with a digit. The stdlib follows these conventions:

| Kind                     | Convention         | Example                         |
|--------------------------|--------------------|---------------------------------|
| Types, concepts          | `PascalCase`       | `HashMap`, `Compare`            |
| Routines, fields, blocks | `snake_case`       | `push_back`, `entries_count`    |
| Values (`%` / `#`)       | `snake_case`       | `%next_i`, `#new_data`          |
| Consts, enum variants    | `UPPER_SNAKE_CASE` | `NODE_KEYS`, `TokenKind.EOF`    |

---

## Layout

Layout uses indentation, 4 spaces per level:

```disl
struct Point                      ; declaration header
require T: typename               ; require / conform clauses: column 0, right after the header
    x: F32                        ; members: one level in

routine f(%n: I64) -> I64         ; routine header
    block entry():                ; blocks: one level in
        %m: I64 = %n.add(1)       ; statements: two levels in
        return(%m)
```

- One statement per line.
- `select:` / `switch %v:` arms go one level below the terminator.

### Line Continuation

A statement can span lines in two ways:

1. **Inside open brackets.** A newline inside `(`, `[`, or `{` doesn't end the statement. This is how long parameter
   lists and struct literals are written:

   ```disl
   routine dijkstra(
       #graph:  Ptr<Graph>,
       %source: I64,
       #dist:   Ptr<I64>,
       #alloc:  Ptr<Allocator>
   ) -> Void

   %list: Self = Self {
       data: null,
       length: 0
   }
   ```

2. **Trailing backslash.** Anywhere else, a line ending in `\` continues on the next line:

   ```disl
   branch %better ? improve(%i, %v, %new_dist) \
                  : edge_loop(%i.add(1))
   ```

---

## Top-Level Declarations

A file is a sequence of top-level declarations:

| Declaration              | Page                                               |
|--------------------------|----------------------------------------------------|
| `routine`                | [Routines and Generics](Routines-and-Generics)     |
| `struct`, `enum`         | [Type System](Type-System)                         |
| `const`                  | [Type System](Type-System#const-compile-time-constants) |
| `concept`                | [Algorithms and Concepts](Algorithms-and-Concepts) |
| attributes (`@...`)      | [Attributes](Attributes)                           |

> **Open question:** Disl has no import/module syntax yet. The stdlib files refer to each other's declarations
> directly, and the prelude is described as auto-imported. See [Roadmap](Roadmap#open-questions).
