# Modules

> **Status: Draft, partly implemented.** The compiler parses `module` and `import` lines, records each declaration's
> module, and checks that an import names a module some file declares; every stdlib file declares its module
> (the layout below). Names are still one solution-wide namespace, so an import doesn't change lookup yet, and
> qualified paths (`Standard::Format::represent_with`) and aliases don't exist yet. `private` is implemented. See
> [Roadmap](Roadmap#open-questions) #6. The syntax in the examples is illustrative where it isn't implemented.

---

## Decided

### A module is a namespace

A module names things and does nothing else: it isn't a unit of encapsulation, compilation, or linking. The unit of
compilation is the *solution*, the code compiled together to make one application. Each file
declares its module in the source, so a module doesn't follow the file or directory layout, and several files can
declare the same module.

```tessera
module Standard::Format
```

- Module paths use `::`; module names are PascalCase (`Standard::Collection`).
- `.` keeps its current jobs: a type's namespace (`F128.from_bits`), method calls, and field access. A path reads as
  modules, then a type, then a member:

```tessera
%x : F128 = Standard::Core::F128.from_bits(%bits)
Standard::Format::represent_with(%out, %n, %spec)
```

- The stdlib is one module, with submodules below it.

### Only Standard::Core is imported automatically

A program names what it uses by its path, imports a module, or shortens a name with an alias. The one exception is
`Standard::Core` (decided 2026-09-29): every file imports it without saying so. It holds the built-in types the
compiler provides (`S64`, `Bool`, `Ptr<T>`), `Option`, `Result`, `String`, the concepts `Equal` / `Hash` /
`Compare`, and the prelude's intrinsics. Everything else takes an import: `print` of a number needs
`import Standard::Format`, a `List` needs `import Standard::Collections`.

### The module line and imports

Decided 2026-09-28. A file's first declaration names its module, and its imports follow:

```tessera
module Demo::Hello

import Standard::Core
import Standard::Format
```

- At most one `module` line, before everything else; a file without one belongs to the solution's unnamed root.
- `import` lines come right after it, before any other declaration. Each names a module some file declares (a
  parent such as `Standard` counts), or it's an error.
- An import makes the module's public names usable unqualified in the importing file (in effect since
  2026-09-29). A file also sees its own module's names. An import isn't re-exported, and it doesn't reach
  submodules (`import Standard` doesn't bring in `Standard::Format`'s names).
- A qualified path reaches any public name without an import: `Standard::Format::write_str(%out, "x")`,
  `%l : Standard::Collections::List<S64> = ...`. The built-in types answer to `Standard::Core::S64` as well as `S64`.
- A name the file can't see is an error that says where it is: "record 'List' is in Standard::Collections; import
  Standard::Collections or write Standard::Collections::...".
- Names are still unique across the solution for now (the checker's rule is stricter than "unique under its
  parent"), so two imports can't both offer a name yet.

### Routines on a type follow the type or an import

Decided 2026-09-29. A routine declared in the type's own module goes wherever the type goes, like Rust's inherent
methods: `List<T>.push` needs no import beyond whatever names `List`. A routine another module adds to the type needs
that module imported, like C#'s extension methods: `S64.represent` is declared in `Standard::Format`, so
`%n.represent(%out)` needs `import Standard::Format`.

One exception keeps generic code working: a call on a value whose type came from a type parameter finds the routine
whatever module declares it. `Option<T>.represent` (in `Standard::Core`) calls `%value.diagnose(%out)` for its
payload; with `T = S64`, that's `Standard::Format`'s `S64.diagnose`, which Core doesn't import. The routine's
constraint (`T: Diagnose<T>`) already vouches for the method, and the conformance was checked where it was declared.

`write(%out, "...")` and `print("...")` call `Standard::Format::write_str` through its path, so printing text needs
no import; a value in braces calls its `represent`, which follows the rule above.

### Aliases

An alias can name a type or a whole module:

```tessera
alias Standard::Core::F128 as F128
alias Standard::Format as Fmt
```

An alias declared inside a module belongs to that module like any other declaration, so the module can export it.

### Names don't collide

Two things with the same name under the same parent are an error, whether they're modules, types, or one of each.
So in `A::B`, `B` names exactly one thing. A submodule isn't named after its main type: `F128` sits in a module
like `Standard::Core`, as `Standard::Core::F128`, not in a `Standard::F128` module of its own.

The same holds for a type's routines, wherever they're declared: `U64.midpoint` names one routine. A `private`
declaration is the exception. It doesn't claim its name outside its own file, so a program may declare its own
`NODE_KEYS` or `c_malloc` next to the stdlib's private ones; in the private one's file, that one is visible.

### Routines on a type from another module

Any module may add routines to a type declared in another module, as long as the type isn't `private` (decided
2026-09-28). `Standard::Alloc` can declare `routine String.concat(...)` for the core `String`, and a program can give
`U64` a `double` method. Two rules keep this from turning into monkey-patching:

- **No overriding.** An added routine can't reuse a name the type already has (the rule above), so adding a routine
  never changes what an existing call means.
- **No reaching in.** An added routine sees only the type's public fields; `private` fields stay with the declaring
  file.

The compiler implements both today, with files standing in for modules.

### Visibility

| Level | Visible to | How |
|-------|------------|-----|
| file | the declaring file | `private` |
| module | files that declare the same module | `internal` (decided 2026-09-29, M12) |
| solution | every file that imports the module, or names it by path | the default |
| outside the solution | other solutions | listed in the solution's interface source |

`internal` hides stdlib helpers that several files of one module share but users shouldn't call (`F128Extended`,
`div_3by2`, the CORE-MATH `cm_*` routines). It applies to declarations and record fields, like `private`, and a
qualified path doesn't get around it. A submodule is a different module, so it doesn't see its parent's internal
names.

Everything that isn't `private` is visible by default. Because a module is only a namespace, helpers can be
shared between files and directories freely: the F128 helpers split across `types/F128.tess`, `f128_math.tess`, and
`wide_div.tess` don't have to become one file to stay out of reach.

`private` also applies to a record field (decided 2026-09-28). Only the declaring file can read or write a private
field or build the record with a literal; other files go through that file's routines. It's the one keyword for
hiding, for declarations and fields alike: there's no separate `secret`, and security-sensitive data (constant-time
handling, zeroing) would be a different attribute if it's ever needed. The compiler enforces both today: a
reference from another file is an error ("routine 'u256_limb' is private to stdlib/div256.tess").

```tessera
private routine audit(%a: Account) -> Bool  // only this file can call it

record Account
    id : U64
    private balance: U64
```

### Declarations and implementations

Every routine has a declaration, and an implementation is optional: the declaration has to exist before anything can
implement it. A module usually holds both, so an ordinary module is its own interface and needs no second file.

An interface for importers is the same module with the implementations emptied out. It keeps each declaration and
records how to link and call it (symbol, calling convention), the way `@external` routines are declared today:

```tessera
@[symbol("_ZN3Std6Format9write_strENS_4Arch3PtrINS0_8FdWriterEEENS_6StringE"), callconv("c")]
routine write_str(%out: Ptr<FdWriter>, %text: String) -> Void
```

It's written in the same language, with no separate header format, and it controls what other solutions see.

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

- **Record fields** can be kept or emptied, per type. Kept, the size is public and importers can `claim` a slot for the record.
  Emptied, only the API is left, and importers hold it through `Ptr<Foo>`.
- **Preset values** always stay. Importers need them in compile-time expressions, so an interface can't empty them.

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
  symbols follow the Itanium C++ mangling exactly: `Standard::Format::write_str` becomes `_ZN8Standard6Format9write_strE`
  followed by its parameter types. That keeps the ABI close to C++'s. Every type, including `Ptr<T>`, `S128`, and
  `BF16`, is mangled as a named type by its path (`Standard::Core::S128` is `N8Standard4Core4S128E`), not as a C++ built-in.
  Sigils don't appear in symbols.
- **Record layout.** The default follows std430. std140 and other layouts are chosen per record with an attribute.

The stdlib's root module is `Standard` (renamed from `Std` on 2026-09-28). It aims to follow the system ABI; where it can't, adapter modules translate
between the two.

---

## Proposal: Layout for Embedded Targets

> **Status: Proposal (2026-09-28), not decided.** It assumes Tessera aims at embedded work as well as hosted programs
> (Roadmap #19), and answers #25 (stdlib layering) and M10 (the stdlib's submodules) under that assumption. Only the
> interface marker below changes something already decided (M1: emptied modules aren't marked).

A module is a compile-time namespace and nothing more, and everything about which code exists is
settled at build time. Firmware cares about the things a module system can hide: code that runs before
`main`, dependencies on an OS, and code size.

### No module initialization

A module has no initializer, static constructor, or init hook, and nothing runs before `main` (or the reset handler)
that the program didn't write. A module's constants are compile-time values; state lives behind pointers the program
passes around.

### The stdlib in layers

The stdlib splits by what each part needs from its environment. A layer is a set of modules, and each layer depends
only on the ones above it:

| Layer | Modules | Needs | Holds |
|-------|---------|-------|-------|
| core | `Standard::Core`, `Standard::Format` | nothing (freestanding) | the numeric types, `Bool`, `Char`, `Byte`, `Ptr` (in `Standard::Core` since 2026-09-28; M6 had put them in `Std::Arch`); `Option`, `Result`, `Unit`, `String` (a view), `Array<T, N>`, the concepts, `sort`, hashing, UTF-8, `panic`; `Writer`, `Represent`, `SliceWriter`, `CountWriter`, `BufWriter<W>`, integer and float formatting and parsing |
| alloc | `Standard::Alloc` | core | the `Allocator` record and `alloc` / `realloc` / `%p.free(%alloc)`; allocators that need no OS, such as an arena over a caller's buffer |
| collections | `Standard::Collections` | alloc | `List`, `CircularList`, `Dict`, `Set`, `SortedDict`, `SortedSet`, `SortedList`, `PriorityQueue`, and their iterators |
| os | `Standard::Os` | alloc, libc / POSIX | `FdWriter`, `StdoutWriter`, the `io` binding, the `malloc` heap allocator, the default panic handler, process exit |

`Standard::Alloc` and `Standard::Collections` are separate modules on purpose. The allocator contract is tiny and useful on its
own (a driver that takes an `Allocator` for its buffers doesn't need a hash map), and the collections are a large
body of code that a firmware image may not want at all. Collections already take their allocator as an explicit
parameter, so moving them costs nothing at the call sites. `Array<T, N>` stays in `Standard::Core`: it never allocates.

Two things in today's files have to move to keep the layers clean:

- **panic.** `panic` writes a message to stderr and exits, which needs an OS. In the proposal, `Standard::Core` declares
  the handler as a link-time symbol (an `@external` routine, say `tessera_panic_handler(%code: TrapCode, %message:
  String)`), `Standard::Os` exports the current behavior as the default, and a bare-metal program exports its own (halt,
  blink an LED, reset). A program that uses neither gets a link error that names the missing handler.
- **memcpy and memset.** `zero` and `copy` call libc today. In core they would use the LLVM intrinsics, which on a
  freestanding target still lower to `memcpy` / `memset` calls; those come from compiler-rt or the program, as in C
  and Rust's `core`.

A target declares which layers it provides. Referring to a module the target lacks (`Standard::Os` on
`thumbv7em-none-eabihf`) is a compile error that names the layer, not a link error about `write`.

Current files map roughly as follows (this is the M10 answer):

| Module | Files today |
|--------|-------------|
| `Standard::Core` | `types/S*.tess`, `U*.tess`, `Byte.tess`, `Char.tess`, `Bool.tess`, `Ptr.tess`, `F16` … `F128.tess`, `div256.tess`, `wide_div.tess`, `f128_core/`, `f128_math.tess`, `f128_extra.tess`, `conversions.tess`, `types/Option.tess`, `Result.tess`, `Unit.tess`, `Void.tess`, `String.tess` and its iterators, `collection/Array*.tess`, `algorithm/`, `hash.tess`, `utf8.tess`, the core half of `panic.tess`, `zero` / `copy` from `memory.tess` |
| `Standard::Format` | `format.tess` without `FdWriter`, `ryu.tess`, `ryu_tables.tess`, `float_parse.tess`, `bignat.tess` |
| `Standard::Alloc` | `Allocator`, `alloc`, `realloc`, `free` from `memory.tess` |
| `Standard::Collections` | `collection/` except `Array*` |
| `Standard::Os` | `io.tess`, `FdWriter`, the heap allocator from `memory.tess`, the hosted half of `panic.tess` |

`String.concat` allocates, so `Standard::Alloc` declares it as a routine on the core `String` (see
[Routines on a type from another module](#routines-on-a-type-from-another-module)).

### Targets choose modules, not code inside them

There is no conditional import and no `#[cfg]`. A declaration that differs per target keeps using
[`@target`](Attributes#target), as `memory.tess` does for `CSize`. Code that exists only on some targets lives in its
own module: `Standard::CortexM` for interrupt control, system registers, and the vector table layout,
`Standard::X86_64` for its intrinsics, and board support as ordinary user modules. Which of those a build includes
is the solution's choice, written down once:

```text
; illustrative only: the manifest's syntax is undecided
solution Blinky
    target:  "thumbv7em-none-eabihf"
    std:     Core, Format, Alloc
    sources: "src/", "board/stm32f4/"
    link:    "board/stm32f4/memory.ld"
```

This makes the earlier decision "the programmer picks which sources are compiled" (M1) a file instead of a command
line, and it's where a linker script and memory regions belong.

### Only reachable code is emitted

A firmware image's size is its flash budget. The compiler should emit only what is reachable from `main`, from
exported routines (`@export`, interrupt handlers, the panic handler), and from the vector table, instead of every
non-generic routine it read. Generic routines already work this way, since they're instantiated on use.

### Interfaces are marked

Firmware is almost always built from full source, so interface files matter mainly for shipped libraries. When one is
written, it says so at the top (`module Foo interface`). Only an interface may declare a routine without a body; in an
ordinary module a routine without `block entry():` stays an error unless it is `@external`. This answers M11, and it
reverses M1's "an emptied module is not marked".

### What this leaves to other questions

Hardware access itself is outside the module system: volatile loads and stores (Roadmap #20), mutable globals for
interrupt state (#21), and placement (`@section`, vector tables, #22) are what `Standard::CortexM` would be written
with. The index type on 32-bit targets (#24) decides whether `Standard::Collections` is cheap on an MCU.

---

## Open Questions

| # | Question |
|---|----------|
| M10 | **The stdlib's submodules.** The root is `Standard`. How do the current `stdlib/` files map onto submodules (`Standard::Core` for the numeric types, and the rest)? The mapping in [Proposal: Layout for Embedded Targets](#proposal-layout-for-embedded-targets) is now declared in every stdlib file (2026-09-28): `Standard::Core`, `Standard::Format`, `Standard::Alloc`, `Standard::Collections`, `Standard::Os`. `memory.tess` (in `Standard::Alloc`) and `panic.tess` (in `Standard::Core`) still hold the libc parts that belong in `Standard::Os`, until they're split. |
| M11 | **Body-less declarations and the entry rule.** Since 2026-09-28 the compiler rejects a routine with no body unless it is `@external`, and a body must start with `block entry():`. An emptied interface module (above) is exactly a set of body-less declarations, so interface sources will need an exemption: a marker on the module or file, or a rule that a solution's interface source may declare without implementing. Undecided; nothing is affected until modules exist. The embedded proposal below suggests a marker (`module Foo interface`). |
