# Modules

> **Status: Draft.** Nothing on this page is implemented. Today the compiler reads the whole stdlib and the program
> into one namespace, and every declaration is visible everywhere (see [Roadmap](Roadmap#open-questions) #6). This
> page records the direction agreed so far and the questions still open. The syntax in the examples is illustrative,
> not final.

---

## Decided

### A module is a namespace

A module names things and does nothing else: it isn't a unit of encapsulation, compilation, or linking. The unit of
compilation is the *solution*, the code compiled together to make one application. Each file
declares its module in the source, so a module doesn't follow the file or directory layout, and several files can
declare the same module.

```tessera
module Std::Format
```

- Module paths use `::`; module names are PascalCase (`Std::Collection`).
- `.` keeps its current jobs: a type's namespace (`F128.from_bits`), method calls, and field access. A path reads as
  modules, then a type, then a member:

```tessera
%x: F128 = Std::Types::F128.from_bits(%bits)
Std::Format::format_with(#out, %n, %spec)
```

- The stdlib is one module, with submodules below it.

### Nothing is imported automatically

There's no prelude of names. A program names what it uses by its path, or shortens it with an alias. That includes
the built-in types the compiler provides (`S64`, `Bool`, `Ptr<T>`): they need an alias too. They live in
`Std::Arch` (the other candidate was a top-level `Arch`), so a program starts with aliases like
`alias Std::Arch::S64 as S64`.

### Aliases

An alias can name a type or a whole module:

```tessera
alias Std::Arch::F128 as F128
alias Std::Format as Fmt
```

An alias declared inside a module belongs to that module like any other declaration, so the module can export it.

### Names don't collide

Two things with the same name under the same parent are an error, whether they're modules, types, or one of each.
So in `A::B`, `B` names exactly one thing. A submodule isn't named after its main type: `F128` sits in a module
like `Std::Arch`, as `Std::Arch::F128`, not in a `Std::F128` module of its own.

### Visibility

| Level | Visible to | How |
|-------|------------|-----|
| file | the declaring file | `private` |
| solution | everything compiled with it | the default |
| outside the solution | other solutions | listed in the solution's interface source |

Everything that isn't `private` is visible by default. Because a module is only a namespace, helpers can be
shared between files and directories freely: the F128 helpers split across `types/F128.tess`, `f128_math.tess`, and
`wide_div.tess` don't have to become one file to stay out of reach.

`private` also applies to a record field (decided 2026-09-28). Only the declaring file can read or write a private
field or build the record with a literal; other files go through that file's routines. It's the one keyword for
hiding, for declarations and fields alike: there's no separate `secret`, and security-sensitive data (constant-time
handling, zeroing) would be a different attribute if it's ever needed. The compiler enforces both today: a
reference from another file is an error ("routine 'u256_limb' is private to stdlib/div256.tess").

```tessera
private routine audit(%a: Account) -> Bool      ; only this file can call it

record Account
    id:              U64
    private balance: U64
```

### Declarations and implementations

Every routine has a declaration, and an implementation is optional: the declaration has to exist before anything can
implement it. A module usually holds both, so an ordinary module is its own interface and needs no second file.

An interface for importers is the same module with the implementations emptied out. It keeps each declaration and
records how to link and call it (symbol, calling convention), the way `@external` routines are declared today:

```tessera
@[symbol("_ZN3Std6Format9write_strENS_4Arch3PtrINS0_8FdWriterEEENS_6StringE"), callconv("c")]
routine write_str(#out: Ptr<FdWriter>, %text: String) -> Void
```

It's the same language, not a separate header format. It controls what other solutions see.

An emptied module is written by hand, and nothing marks it as special: a module whose implementations are empty is
just a module with no implementations. Which sources get compiled is the programmer's choice too. To build against a
solution through its interface, compile the emptied module instead of the full source.

### Checking declarations against implementations

| Case | Result |
|------|--------|
| an implementation with no matching declaration | compile error |
| a declaration with no implementation, used | link error |
| a declaration with no implementation, unused | fine |

So an implementation can't drift from its declaration the way C code drifts from its header: a changed signature no
longer matches, and the compiler rejects it.

### What an interface keeps

The author of an emptied module chooses what to empty. Two cases:

- **Record fields** can be kept or emptied, per type. Kept, the size is public and importers can `alloca` the record.
  Emptied, only the API is left, and importers hold it through `Ptr<Foo>`.
- **Const values** always stay. Importers need them in compile-time expressions, so an interface can't empty them.

### Link dependencies go one way

A module may depend on other modules and on shared libraries. A shared library must not depend on a module: it is
built ahead of time, and a module only exists as source compiled into whoever uses it. Linking isn't the module
boundary. Most code links statically, so a shared library is a separate, less common case.

The stdlib is a module, so it's on the depending side: it depends on shared libraries such as the C runtime. A
shared library written in Tessera presents itself to its users as a module that follows the system ABI.

### A Tessera ABI

Tessera code crosses a shared library's boundary through a Tessera-to-Tessera ABI, not only the C ABI through `@export`. That
makes two things part of the ABI:

- **Symbol mangling**, including the module path. Modules are declared in the source like C++ namespaces, and
  symbols follow the Itanium C++ mangling exactly: `Std::Format::write_str` becomes `_ZN3Std6Format9write_strE`
  followed by its parameter types. That keeps the ABI close to C++'s. Every type, including `Ptr<T>`, `S128`, and
  `BF16`, is mangled as a named type by its path (`Std::Arch::S128` is `N3Std4Arch4S128E`), not as a C++ built-in.
  Sigils don't appear in symbols.
- **Record layout.** The default follows std430. std140 and other layouts are chosen per record with an attribute.

The stdlib's root module is `Std`. It aims to follow the system ABI; where it can't, adapter modules translate
between the two.

---

## Open Questions

| # | Question |
|---|----------|
| M3 | **The rest of an interface.** Record fields and const values are settled. Still open: a generic routine's body (importers instantiate it, so emptying it makes the routine unusable from outside; is that an error at the instantiation?), `concept` declarations and `conform` clauses, and which attributes stay (`@target`, `@nounwind`). |
| M11 | **Body-less declarations and the entry rule.** Since 2026-09-28 the compiler rejects a routine with no body unless it is `@external`, and a body must start with `block entry():`. An emptied interface module (above) is exactly a set of body-less declarations, so interface sources will need an exemption: a marker on the module or file, or a rule that a solution's interface source may declare without implementing. Undecided; nothing is affected until modules exist. |
| M10 | **The stdlib's submodules.** The root is `Std`. How do the current `stdlib/` files map onto submodules (`Std::Arch` for the numeric types, and the rest)? |
