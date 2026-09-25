# Modules

> **Status: Draft.** Nothing on this page is implemented. Today the compiler reads the whole stdlib and the program
> into one namespace, and every declaration is visible everywhere (see [Roadmap](Roadmap#open-questions) #6). This
> page records the direction agreed so far and the questions still open. The syntax in the examples is illustrative,
> not final.

---

## Decided

### A module is a namespace

A module names things and does nothing else: it isn't a unit of encapsulation, compilation, or linking. Each file
declares its module in the source, so a module doesn't follow the file or directory layout, and several files can
declare the same module.

```disl
module Std::Format
```

- Module paths use `::`; module names are PascalCase (`Std::Collection`).
- `.` keeps its current jobs: a type's namespace (`F128.from_bits`), method calls, and field access. A path reads as
  modules, then a type, then a member:

```disl
%x: F128 = Std::Types::F128.from_bits(%bits)
Std::Format::format_with(#out, %n, %spec)
```

- The stdlib is one module, with submodules below it.

### Nothing is imported automatically

There's no prelude of names. A program names what it uses by its path, or shortens it with an alias.

### Visibility

| Level | Visible to | How |
|-------|------------|-----|
| file | the declaring file (or the same script unit) | `priv` |
| compilation unit | everything compiled with it | the default |
| outside the unit | other compilation units | listed in the unit's interface source |

Everything that isn't `priv` is visible by default. Because a module is only a namespace, helpers can be shared
between files and directories freely: the F128 helpers split across `types/F128.disl`, `f128_math.disl`, and
`wide_div.disl` don't have to become one file to stay out of reach.

### Declarations and implementations

Every routine has a declaration, and an implementation is optional: the declaration has to exist before anything can
implement it. A module usually holds both, so an ordinary module is its own interface and needs no second file.

An interface for importers is the same module with the implementations emptied out. It keeps each declaration and
records how to link and call it (symbol, calling convention), the way `@external` routines are declared today:

```disl
@[symbol("_D.Std.Format.write_str"), callconv("c")]
routine write_str(#out: Ptr<FdWriter>, %text: String) -> Void
```

It's the same language, not a separate header format. It controls what other compilation units see.

### Link dependencies go one way

A module may depend on other modules and on shared libraries. A shared library must not depend on a module: it is
built ahead of time, and a module only exists as source compiled into whoever uses it. Linking isn't the module
boundary. Most code links statically, so a shared library is a separate, less common case.

---

## Open Questions

| # | Question |
|---|----------|
| M1 | **Emptied modules.** Emptying a module is mechanical: does the compiler or a tool produce it, or is it written by hand? How does an importer pick the emptied module rather than the full source, and what marks a file as one? |
| M2 | **Checking declarations against implementations.** When a declaration and its implementation are in different files, the compiler should reject a mismatch. C doesn't check, which lets headers and code drift silently. |
| M3 | **What can't be emptied.** Generic routine bodies, since importers instantiate them. Struct fields: kept (the size is public, so importers can `alloca` it) or dropped (opaque, `Ptr<Foo>` only), chosen per type? Const values used in compile-time expressions. `concept` declarations and `conform` clauses. Which attributes stay (`@target`, `@nounwind`). |
| M4 | **"Script unit".** `priv` means the file "or the same script unit". What exactly is a script unit? |
| M5 | **Alias syntax.** For example `alias Std::Types::F128 as F128`. Can an alias name a whole module? |
| M6 | **Built-in types.** Do `I64`, `Bool`, and `Ptr<T>`, which the compiler provides, need a path or an alias like everything else? |
| M7 | **A module and a type with the same name.** Both are PascalCase, so in `A::B` the parser can't tell whether `B` is a module or a type. Can a module and a type share a name under the same parent? If not, how is a submodule named after its main type (`Std::F128::F128`)? |
| M8 | **The stdlib inside a shared library.** The stdlib is a module, and a shared library can't depend on a module. Can a shared library compile a copy of the modules it uses into itself? Disl has no mutable globals (#21), so two copies can't disagree about state, but a type from the copy must not cross the library's boundary. |
| M9 | **What crosses a shared library's boundary.** The C ABI only, through `@export`? Or a Disl-to-Disl ABI, which would fix symbol mangling (including the module path) and struct layouts as part of the ABI? |
| M10 | **Name of the stdlib's root module.** `Std`, `Disl`, or something else? Also: how submodules map onto the current `stdlib/` files. |
