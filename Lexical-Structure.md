# Lexical Structure

The surface syntax of a Tessera source file (`.tess`).

---

## Comments

`//` starts a comment that runs to the end of the line, and `///` starts a doc comment. There are no block
comments. (Until 2026-09-28 comments started with `;`; the compiler now rejects `;` with a hint.)

```tessera
// full-line comment
x : S64 = 42  // trailing comment

/// Divides with remainder. The divisor must be nonzero.
///
/// - `u`: the dividend
/// - `d`: the divisor
routine u256_divrem(u: U256, d: U256) -> U256DivRem
```

A doc comment documents what directly follows it: a declaration (routine, record, choice, preset, concept, conform,
or the attribute line above one), a record field, a choice member, or a concept's required routine. Its text is
Markdown: `` `code` ``, lists, and paragraphs separated by a `///` line. Parameters are described in a list, by
name. File headers, section rules (`// -- limbs ---`), and comments inside routine bodies are plain
`//` comments.

---

## Keywords (23)

| Group        | Keywords                                                                                |
|--------------|-----------------------------------------------------------------------------------------|
| Declarations | `routine`, `block`, `record`, `choice`, `variant`, `preset`, `concept`, `conform`, `when`, `require`, `typename`, `private` |
| Modules      | `module`, `import`                                                                      |
| Terminators  | `jump`, `branch`, `when`, `return`, `unreachable`, `continue`                           |
| Memory       | `claim`                                                                                 |
| Literals     | `true`, `false`, `null`                                                                 |

`when` is listed twice but counted once: it starts a conformance's conditions and the multi-way branch.

Contextual names that are not keywords:

- `Self`: the owning type inside a type-associated routine or concept (see [Type System](Type-System#self))
- `_`: the default arm of `when`
- `trap`: an ordinary `@noreturn` routine in the prelude

---

## Names

Values, types, routines, blocks, fields, and presets are all plain names; there are no sigils. Conventions keep the
kinds apart at a glance: types, type parameters, and choice members and variant cases are PascalCase (`List`, `T`,
`Color.Red`), presets are UPPER_CASE (`NODE_KEYS`), and values, routines, fields, and blocks are snake_case.

A bare name in a routine body is a value when one is in scope there: a routine parameter, a parameter of the current
block, a binding above it in the block, or the payload a `when` arm binds (in that arm's target). Otherwise it's a
routine or a preset. A value may not take the name of a routine or preset the file can see ("'copy' names a value
here and routine 'copy'; rename the value"), so a bare name always means one thing. Blocks are a separate namespace:
their names appear only as targets of `jump`, `branch`, and `when`.

`%` and `#` may still start a name, as ordinary characters with no meaning (`%x` and `x` are different names); values
were written `%value` and `#pointer` before 2026-09-29. `@` starts an attribute.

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
| Values (`%` / `#`)       | `snake_case`       | `next_i`, `new_data`          |
| Presets, choice variants   | `UPPER_SNAKE_CASE` | `NODE_KEYS`, `TokenKind.EOF`    |

---

## Layout

Layout uses indentation, 4 spaces per level:

```tessera
record Point  // declaration header
require T: typename  // require / conform clauses: column 0, right after the header
    x : F32  // members: one level in

routine f(n: U64) -> U64  // routine header
    block entry():  // blocks: one level in
        m : U64 = n.add(1)  // statements: two levels in
        return(m)
```

- One statement per line.
- `when:` / `when v:` arms go one level below the terminator.

### Line Continuation

A statement can span lines in two ways:

1. **Inside open brackets.** A newline inside `(`, `[`, or `{` doesn't end the statement. This is how long parameter
   lists and record literals are written:

   ```tessera
   routine dijkstra(
       graph:  Ptr<Graph>,
       source: S64,
       dist:   Ptr<S64>,
       alloc:  Ptr<Allocator>
   ) -> Void

   list : Self = Self {
       data: null,
       length: 0
   }
   ```

2. **Trailing backslash.** Anywhere else, a line ending in `\` continues on the next line:

   ```tessera
   branch better ? improve(i, v, new_dist) \
                  : edge_loop(i.add(1))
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
