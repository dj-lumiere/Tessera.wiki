# Roadmap

---

## v0.1 (Target: June–July 2026)

Implement the current specification.

**Compiler:**

- Write compiler in C# (or C)
- LLVM IR backend
- Full support for the above specification

**Standard Library:**

- Prelude (auto-import — comparisons, division, shift, conversions, float, bit builtins)
- Memory + Allocator pattern
- List, String
- I/O (print, println, print_int)
- Math (abs, min, max)
- UTF-8 helpers
- I8 classification

**Documentation and Examples:**

- README
- Introductory examples (binary search, Caesar cipher)
- 5–10 additional examples

---

## v0.2 – v0.4

Incorporate user feedback.

- Bug fixes, small improvements
- Missing sugar additions
- Additional stdlib (HashMap, etc.)
- IDE tooling (VS Code extension, vim/neovim)
- Improved error messages

---

## v0.5

Concurrency and advanced features.

- **Atomic\<T>** + memory ordering
- **Threading primitives** (thread create, yield, join)
- **Mutex** (futex-based or spinlock)
- **Macro system** (user-defined idioms)
- **Runtime interface/vtable system** (optional)
- **C transpile backend** (optional)
- `&&`, `||` (short-circuit, optional)

---

## v1.0

Stabilization.

- **Self-hosting** — Disl compiler written in Disl
- **Stable specification** — no breaking changes
- **Rich stdlib** (BTreeMap etc. fully implemented)
- **Large data structures** — bindings or user-written
- **Fallback mangling** (compatibility option, v0.5+)

---

## Current Status (v0.1 in progress)

- [x] Language specification v12 finalized
- [x] Stdlib designed and written (~7,000 lines)
- [x] Playground examples (Dijkstra, segment tree, union demo)
- [ ] Compiler implementation (C# skeleton ready)
- [ ] LLVM IR code generation
- [ ] Test suite

---

## Size Estimates

| Code type                        | Verbosity vs C |
|----------------------------------|----------------|
| Small algorithms (sort)          | 1.0 – 1.5×     |
| Data structure helpers           | 1.0 – 1.3×     |
| Loop-heavy code                  | 2 – 3×         |
| Large data structures (BTreeSet) | 1.5 – 2×       |

**Learning curve:**

- Block parameter idiom: a few days
- Sigils + memory ops: a few days
- Full specification: 1–2 weeks

**Target audience:**

- Primary: compiler writers, IR learners/researchers
- Secondary: systems tool authors, small interpreter writers
- NOT: general applications, large-scale projects
