# Hardware and Data

> **Status: partly implemented.** A `#[wazi]` function attribute is enforced (SEM121, SEM122): `syscall` and the virtual board's pin calls (`ubao_andika`, `ubao_soma`, see [Standard Library](Standard-Library)) run only inside one. The `wazi { ... }` block keyword does not exist yet, and none of `Kiashiria`, `Pini`, `Bafa<T>`, or the other hardware functions exist in `core/parser/src/ast.rs`'s `ValueType` enum or `core/evaluator/src/value/mod.rs`'s `Value` enum; the Takwimu/Safu and Akili surface has no runtime backing at all. Nothing in the codebase references `Takwimu`, `Akili`, `safu`, or `pakia` at all. See [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md) — this doc's own "not yet started" list — for the canonical status. This page describes designed/intended architecture, not working code.

Sources: [wazi-hardware-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/wazi-hardware-design.md), [takwimu-akili-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/takwimu-akili-design.md), and [docs/spec/05-standard-library.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/05-standard-library.md)'s "Hardware / Nguvu" and "Moduli ya Takwimu na Safu" sections.

## `wazi` (unsafe blocks) and hardware primitives

Phase IV per the roadmap. `wazi` is Asili's unsafe-block equivalent — the explicit escape hatch for manual memory management and hardware access that the language's default ownership model otherwise forbids, paralleling Rust's `unsafe`.

### What the spec says lives inside it

| Item | Kind | Spec source |
|---|---|---|
| `Biti8`/`Biti16`/`Biti32`/`Biti64`/`uBiti*` | fixed-width integers | usable inside `wazi` **or** outside it when performance/memory is critical — the one item on this list not `wazi`-exclusive |
| `Kiashiria` | raw pointer type | "used only in `wazi` blocks" |
| `vuta_vifaani(data)` | accelerator offload (GPU/NPU/DSP) | hardware function |
| `anwani_ya(kitu)` | address-of | hardware function |
| `tenga_kumbukumbu(saizi)` | manual heap allocation | hardware function |
| `piga_pini(namba, hali)` | GPIO for sensor data | hardware function |
| `Pini` | typed GPIO pin handle (input/output) | typed hardware handle |
| `Bafa<T>` | contiguous, alignment-guaranteed buffer for accelerators | typed hardware handle |

This is earlier-stage than the data-shapes work (`Mfululizo`/`Seti`/etc. — see [Data Shapes and Memory](Data-Shapes-and-Memory)): there isn't even a placeholder TODO comment naming these as pending `Value` variants. No type-level recognition exists yet at all.

### An existing inconsistency worth knowing: `syscall` has no `wazi` gate today

`core/evaluator/src/builtins/syscall.rs` registers a raw `syscall(nr, a, b, c)` builtin — conceptually adjacent to the "hardware-level control inside `wazi` blocks" the spec describes, though not literally named in its hardware-primitives list. It's a stub today (`FIXME(Phase IV): always returns Anuani(0) — no actual syscall is issued`), but **nothing about its wiring restricts it to a `wazi` context**: it's registered like any other builtin module function, reachable from anywhere via `leta syscall`, with no unsafe-block requirement and no special diagnostic.

This needs a decision before real syscall dispatch is implemented: either `syscall` gets re-gated to require a `wazi` block once one exists (a breaking change, however unlikely given it currently does nothing), or `wazi`'s scope needs to be understood as narrower than "all raw hardware/syscall access."

### Open design questions

- **What does `wazi { ... }` actually change, mechanically?** Two candidate shapes: (1) a lexical scope that relaxes semantic-analyzer checks — e.g. allows `Kiashiria` operations otherwise rejected — which would need the analyzer to track "are we inside `wazi`" as scope state, similar to how it already tracks `loop_depth` for `vunja`/`endelea` validity (a real existing precedent in `core/parser/src/semantic/analyzer.rs`); or (2) a capability/permission gate at the function-call level, where certain builtins simply refuse to be called outside a `wazi` context, checked at the call site rather than by relaxing static checks. These have genuinely different implementation shapes.
- **`Kiashiria` vs. the existing `Anuani` type.** `Value::Anuani(u64)` ("raw memory address, used by syscall and kiungo") already exists and is used by exactly the two stubs (`syscall`, `kiungo`) that `wazi`-gated code would plausibly use. Open question: is `Kiashiria` meant to be a new, distinct type, or is `Anuani` actually the spec's `Kiashiria` under a different name (the same naming-discrepancy pattern found between the spec's `sambamba` and the implemented `tenda`/`subiri_tenda` — see [Concurrency-and-Async](Concurrency-and-Async))? If they're meant to converge, `Anuani` should be renamed or the spec updated, rather than shipping two overlapping types.
- **`Pini`/`Bafa<T>` are inherently platform-specific.** GPIO pin access has no meaning on a desktop/server target — these types only make sense for an embedded target, which per the roadmap's own Phase IV framing doesn't exist yet either (no LLVM backend, no embedded-target build configuration anywhere in the repo). Implementing `Pini`/`Bafa<T>`/`piga_pini` against the current desktop/server-only tree-walk evaluator would have nothing real underneath to control.
- **`tenga_kumbukumbu` and the existing allocator-failure model.** The execution-and-roadmap spec's "Embedded / strict mode" section already specifies that allocation failure should surface as `Tokeo<Tupu, Kosa>` in strict/embedded configurations — `tenga_kumbukumbu`'s return type should follow that already-resolved convention rather than inventing a separate error-handling story for manual allocation.

### Recommended order of work, if this phase starts

1. Resolve the `Anuani`/`Kiashiria` naming question and the `syscall`-gating question — both cheap to settle now, expensive to leave ambiguous once real logic exists.
2. Decide the `wazi` mechanism (static relaxation vs. runtime capability check).
3. `vuta_vifaani`/`anwani_ya`/`tenga_kumbukumbu` — the three hardware functions that don't need an embedded target to make sense (an accelerator, an address-of operator, and manual heap allocation are all meaningful on desktop/server) — can be implemented once (1) and (2) are settled.
4. `Pini`/`Bafa<T>`/`piga_pini` (the GPIO/embedded-specific surface) should wait for an actual embedded compilation target to exist.

## Takwimu/Safu (tensors/data) and Akili (NLP/LLM)

**Not phased at all** — unlike every other unimplemented subsystem in this project's design docs, Takwimu/Safu and Akili have **no entry anywhere** in [docs/spec/07-execution-and-roadmap.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/07-execution-and-roadmap.md)'s feature–phase map (confirmed by grep — neither "Takwimu," "Akili," "safu," nor "pakia" appears there at all). Every other aspirational feature (borrow checker, data shapes, concurrency, `wazi`/hardware, macros) has at least a phase assignment and a dependency note; this doesn't. This is the earliest-stage subsystem of everything documented on this wiki.

### What the spec describes

From `05-standard-library.md`'s "Moduli ya Takwimu na Safu (Data)":

| Surface | Functions | Purpose |
|---|---|---|
| Tensors and linear algebra | `safu.umbo(dim)`, `safu.zao_dot(a, b)`, `safu.geuza()`, `safu.kawaida()` | shape, dot product, transform/transpose, normalize |
| Transformation and calculus | `safu.gradienti(kazi)`, `safu.takwimu(aina)`, `safu.badili(asili, lengo)` | gradient, statistics, convert between representations |
| Data loading | `pakia.csv(njia)`, `pakia.jozi(njia)`, `pakia.gawanya(data, uwiano)` | load CSV, load JSON/pairs, train/test split |

Separately, `06-tooling-and-ecosystem.md` describes **Akili** ("first-class primitives for Swahili NLP and LLM interaction") as, for v1.1, "a submodule of Msingi (StdLib) under the Takwimu/Safu surface" — i.e. the spec positions Akili as living *inside* whatever Takwimu/Safu becomes, not as a separate subsystem. It's also specified as "conditionally compiled... and can be excluded for minimal embedded targets" — a real constraint for whatever design eventually covers this: Akili/Takwimu needs to be a genuinely optional, excludable compilation unit from day one.

### Why this is a fundamentally different kind of "aspirational" than the rest

Every other pending subsystem (borrow checker, data shapes, concurrency, `wazi`) is a **language or runtime primitive** — something extending what the interpreter itself can express, buildable with tools already in this repo (Rust, the existing `Value`/`ValueType` machinery, the existing evaluator). Takwimu/Safu is different: real tensor operations, linear algebra, and gradient computation are themselves substantial pieces of software (what libraries like `ndarray`, `nalgebra`, or BLAS/LAPACK bindings exist to provide). Implementing `safu.zao_dot`/`safu.gradienti` isn't "add a new `Value` variant and a few evaluator match arms" the way `Seti<T>` was — it's "decide which numerical-computing foundation to build or bind to, and design an entire tensor type and operation set on top of it." Akili is further still: NLP/LLM primitives imply either shipping model weights/inference code or binding to an external inference runtime — neither of which this interpreter's current architecture (a tree-walking evaluator, no working FFI/dynamic loading yet — see the `wazi`/`kiungo` sections above and [Design Decisions](Design-Decisions)) has any story for.

### Open questions, before any implementation work is plausible

- **In-tree stdlib module, or external package?** The project already has a real (if narrow — path deps and locally-vendored version deps only) package-dependency mechanism via `[tegemezi]`. A tensor/NLP library is exactly the kind of large, independently-versioned, optional-at-the-edges functionality a package ecosystem usually suits better than a bundled stdlib module — especially given the spec's own "conditionally compiled... excluded for minimal embedded targets" framing already implies optional-dependency-like behavior. Worth deciding explicitly rather than defaulting to "it's stdlib because the spec put it under Msingi."
- **What does `safu`'s tensor type need at the `Value` level?** A dense, contiguous, typed numeric array is a fundamentally different shape from every existing `Value` variant — closer to the hardware surface's `Bafa<T>` (aligned buffer) than to `Orodha<T>` (a `Vec<Value>` — boxed, heterogeneous-capable, not suited to numeric-array operations needing contiguous `f64`/`f32` storage for real performance). Whether `safu`'s tensor type is built on the same `Bafa<T>` primitive `wazi` needs, or is its own independent `Value` variant, is a real design decision with a dependency on that surface's own open questions.
- **File loading (`pakia.csv`/`pakia.jozi`) needs the same Wasm-aware treatment as `faili.rs`.** A browser target has no filesystem — `pakia.*` functions need the same explicit-error-not-silent-no-op convention the file-I/O builtins already establish for `wasm32-unknown-unknown` (see [Wasm Driver](Wasm-Driver)), rather than inventing a new convention.
- **Does Akili need network access (hosted LLM API) or purely local inference?** Completely different implementation shapes (HTTP client + API-key management vs. embedded model + inference engine), and the spec doesn't specify which. The stdlib currently has no HTTP client anywhere — network-based Akili would need that groundwork first, itself unscoped in any phase.

### Recommendation: defer scoping until phased

Given the total absence of phase assignment, the likely dependency on package-manager maturity (registry/git fetching is explicitly out of scope today — see [Package-Management](Package-Management) — which might be a prerequisite if Takwimu/Akili ends up external), and the genuinely open in-tree-vs-external question, the design doc intentionally stops short of proposing an order-of-work the way the `wazi` and macro docs do. The first real step isn't implementation-shaped — it's deciding whether Takwimu/Safu/Akili belongs in this repository's roadmap at all, or should be the first real test of the package ecosystem once registry/git dependency fetching exists.

## See also

- [Data Shapes and Memory](Data-Shapes-and-Memory) — the more-advanced sibling subsystem (type-level recognition already exists for `Mfululizo`/`Seti`/etc.; nothing comparable exists yet for `wazi` or Takwimu/Akili).
- [Roadmap](Roadmap) — phase checklist this page's subsystems are absent from or listed as not-started in.
- [Package-Management](Package-Management) — registry/git dependency fetching status, relevant to the in-tree-vs-external question for Takwimu/Akili.
