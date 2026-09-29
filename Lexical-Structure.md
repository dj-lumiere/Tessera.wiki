# Lexical Structure

The surface syntax of a Tessera source file (`.tess`).

---

## Comments

`//` starts a comment that runs to the end of the line, and `///` starts a doc comment. There are no block
comments. (Until 2026-09-28 comments started with `;`; the compiler now rejects `;` with a hint.)

```tessera
// full-line comment
%x : S64 = 42  // trailing comment

/// Divides with remainder. The divisor must be nonzero.
///
/// - `%u`: the dividend
/// - `%d`: the divisor
routine u256_divrem(%u: U256, %d: U256) -> U256DivRem
```

A doc comment documents what directly follows it: a declaration (routine, record, choice, preset, concept, conform,
or the attribute line above one), a record field, a choice member, or a concept's required routine. Its text is
Markdown: `` `code` ``, lists, and paragraphs separated by a `///` line. Parameters are described in a list, by
their sigiled names. File headers, section rules (`// -- limbs ---`), and comments inside routine bodies are plain
`//` comments.

---

## Keywords (25)

| Group        | Keywords                                                                                |
|--------------|-----------------------------------------------------------------------------------------|
| Declarations | `routine`, `block`, `record`, `choice`, `variant`, `preset`, `concept`, `conform`, `when`, `require`, `typename`, `private`, `internal` |
| Modules      | `module`, `import`                                                                      |
| Terminators  | `jump`, `branch`, `when`, `else`, `return`, `unreachable`, `continue`                   |
| Memory       | `claim`                                                                                 |
| Literals     | `true`, `false`, `null`                                                                 |

`when` is listed twice but counted once: it starts a conformance's conditions and the multi-way branch.

Contextual names that are not keywords:

- `Self`: the owning type inside a type-associated routine or concept (see [Type System](Type-System#self))
- `trap`: an ordinary `@noreturn` routine in the prelude

---

## Sigils

| Sigil | Marks                                                  | Example                      |
|-------|--------------------------------------------------------|------------------------------|
| `%`   | a value: parameters, block parameters, bindings, pointers included | `%count: U64`, `%list: Ptr<List<S32>>` |
| `@`   | attribute                                              | `@noreturn`                  |

Every value is written with `%`, whatever its type: the type at its binding says whether it's a pointer. Types,
routines, blocks, fields, and presets carry no sigil, so a value never collides with any of them (`%round` and the
routine `round` are different names), and a new keyword never breaks a program. `#` has no meaning; it's an ordinary
character that may start a name.

There's one value sigil, not two and not none. A separate pointer sigil (`#`, until 2026-09-29) repeated what the
binding's type already says, since memory is touched only through `load` / `store`. No sigil at all was tried and
reverted: a value could then collide with a routine, preset, or keyword, the prelude's names (`exp`, `round`, `add`)
crowded out common value names, every new keyword broke existing programs, and a code generator had to track all of
it. Other languages settle that with shadowing rules; one sigil settles it with none.

---

## Punctuation

| Token | Meaning                                                   |
|-------|-----------------------------------------------------------|
| `:`   | type annotation, block/arm header, record literal field   |
| `=`   | binding (with a type annotation) or store (without one)   |
| `->`  | return type; `when` arm target                            |
| `? :` | `branch` targets; value select                            |
| `.`   | namespace, method call, field access                      |
| `< >` | generic arguments                                         |
| `[ ]` | index; array literal                                      |
| `{ }` | record literal                                            |

There are no operators. See [Operations](Operations).

---

## Identifiers and Naming

Identifiers are ASCII letters, digits, and `_`, not starting with a digit. The stdlib follows these conventions:

| Kind                     | Convention         | Example                         |
|--------------------------|--------------------|---------------------------------|
| Types, concepts          | `PascalCase`       | `Dict`, `Compare`            |
| Routines, fields, blocks | `snake_case`       | `push_back`, `entries_count`    |
| Values (`%`)             | `snake_case`       | `%next_i`, `%new_data`          |
| Presets, choice variants   | `UPPER_SNAKE_CASE` | `NODE_KEYS`, `TokenKind.EOF`    |

---

## Layout

Layout uses indentation, 4 spaces per level:

```tessera
record Point  // declaration header
require T: typename  // require / conform clauses: column 0, right after the header
    x : F32  // members: one level in

routine f(%n: U64) -> U64  // routine header
    block entry():  // blocks: one level in
        %m : U64 = %n.add(1)  // statements: two levels in
        return(%m)
```

- One statement per line.
- `when:` / `when %v:` arms go one level below the terminator.

### Line Continuation

A statement can span lines in two ways:

1. **Inside open brackets.** A newline inside `(`, `[`, or `{` doesn't end the statement. This is how long parameter
   lists and record literals are written:

   ```tessera
   routine dijkstra(
       %graph:  Ptr<Graph>,
       %source: S64,
       %dist:   Ptr<S64>,
       %alloc:  Ptr<Allocator>
   ) -> Void

   %list : Self = Self {
       data: null,
       length: 0
   }
   ```

2. **Trailing backslash.** Anywhere else, a line ending in `\` continues on the next line:

   ```tessera
   branch %better ? improve(%i, %v, %new_dist) \
                  : edge_loop(%i.add(1))
   ```

---

## Top-Level Declarations

A file is a sequence of top-level declarations:

| Declaration              | Page                                               |
|--------------------------|----------------------------------------------------|
| `routine`                | [Routines and Generics](Routines-and-Generics)     |
| `record`, `choice`         | [Type System](Type-System)                         |
| `preset`                 | [Type System](Type-System#preset-compile-time-constants) |
| `concept`                | [Algorithms and Concepts](Algorithms-and-Concepts) |
| attributes (`@...`)      | [Attributes](Attributes)                           |

> **Open question:** Tessera has no import/module syntax yet. The stdlib files refer to each other's declarations
> directly. The planned design is in [Modules](Modules) (draft).
