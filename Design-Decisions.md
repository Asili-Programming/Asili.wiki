# Design Decisions

Curated summary of Asili's resolved design conflicts and open questions — the "why" behind the language's semantic decisions, not just the "what." These are the definitive resolutions for the Asili v1.1 Substrate, following the language's own Explicit Failure and Zero-Cost Abstractions principles.

Normative source: [docs/spec/08-resolved-decisions.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/08-resolved-decisions.md)

For *implementation* status of these decisions (as opposed to the language-design rationale below), see [Roadmap](Roadmap) and [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md) — this page is about what was decided and why; that doc is about what's actually built.

---

## 9.1 Types and semantics

**Question:** How should errors, string display, string length, math fallibility, numeric literals, floating-point edge cases, and panics be handled?

**Resolution:**
- Errors use **`Tokeo<T, E>`**, with user-defined error types supported; `KOSA(maelezo)` is the common simple case.
- `Namba -> Neno` conversion goes through a trait, **`Onyesheka`** (Display) — standard types implement it, and `x kama Neno` uses it.
- `Neno.urefu()` returns **grapheme clusters**; `Neno.biti_ngapi()` returns **bytes**.
- Math splits into infallible (`jumla`, `tofauti`, `zao`, `duara`, `absolute`) and fallible (`gawio`, `kipeo`, `mizizi` — return `Tokeo<Namba, Kosa>`).
- An integer literal like `2026` defaults to **Namba (f64)** unless context requires otherwise.
- `Namba` follows IEEE 754: `Ukomo`, `-Ukomo`, `Siyo_Namba` are first-class numeric states, not errors.
- `Mfuriko` (overflow) and `Ufinyu` (underflow) name diagnostic/error vocabulary for fixed-width arithmetic.
- Fixed-width (`Biti*`/`uBiti*`) core operators use deterministic two's-complement wrapping; checked variants must surface overflow/underflow explicitly via `Tokeo`.
- `paparika` (panic) is unrecoverable, uncatchable, reserved for critical conditions — everything else must use `Tokeo`.

**Why:** This is the language's blanket commitment to *explicit failure as data*, not exceptions — recoverable failure is always a `Tokeo`/`Chaguo` value the caller must handle, and the only escape from that discipline (`paparika`) is deliberately narrow and uncatchable so it can't become a de facto exception mechanism. The grapheme-vs-byte string length split (`urefu()` vs `biti_ngapi()`) directly encodes the "Lugha-Mama" (mother tongue) vs. "Nguvu" (performance/systems) duality that runs through the whole spec — a Swahili-first language needs correct-by-default Unicode text handling, while still exposing the byte-level number systems programming needs.

---

## 9.2 Syntax and keywords

**Question:** What are the canonical keywords for bitwise/shift operators, loop forms, the entry point, and import syntax?

**Resolution:**
- Shift: `sogeza_kushoto`, `sogeza_kulia`. Bitwise: `na_biti`, `au_biti`, `xor_biti`, unary NOT `siyo_biti`.
- Arithmetic/comparison/logical/assignment operators (`+ - * / % **`, `== != > < >= <=`, `na au siyo`, `= += -= *= /=`) are core Signal.
- `kwa` loops support both iterator form (`kwa x katika orodha`) and range form (`kwa i kutoka 0 hadi n`).
- `wakati milele { ... }` is the canonical syntax for intentional infinite loops.
- Entry point is `kazi kuu(hoja: Orodha<Neno>) -> Tupu` — CLI args are always passed, may be ignored.
- Imports: selective `leta mfumo::{chapisha, toka}`, or full-module `leta mfumo`.

**Why:** Naming bitwise/shift operators as full Swahili words (rather than symbols like `<<`/`&`/`|`/`^`) keeps the "Signal" (what the language lets you express) consistently readable in the target language rather than switching to symbol-soup for exactly the operators that are hardest to read as symbols even in English-keyword languages. Supporting *both* loop forms for `kwa` avoids forcing either "iterate a collection" or "count a range" into an awkward encoding of the other.

---

## 9.3 Naming and structure

**Question:** How do `Dereva` and `Mfumo` relate, and where does Akili (NLP/LLM) live?

**Resolution:**
- **Split, not synonyms:** `mfumo` is the high-level System API (StdLib); `dereva` is the internal HAL/FFI layer `mfumo` is built on.
- **Akili** is, for v1.1, a submodule of Msingi (StdLib) under the Takwimu/Safu surface — conditionally compiled, excludable for minimal embedded targets.

**Why:** Separating the public stdlib surface from the internal hardware-abstraction layer means `mfumo`'s API can stay stable even if the underlying `dereva` implementation changes per target (posix/win32/wasm/embedded) — the same reasoning as Rust's `std` vs. platform-specific `sys` internals. Placing Akili *inside* Takwimu/Safu rather than as its own top-level module keeps NLP/LLM functionality opt-out-able the same way tensor/data functionality is, rather than needing a second, separate exclusion mechanism for embedded targets.

---

## 9.4 Process and tooling

**Question:** What CI gate enforces documentation, and what's the mainline branch name?

**Resolution:** `pata thibitisha` fails the build if any public `kazi` or `umbo` lacks a documentation string — patch rejected. Mainline branch is **`asili-mainline`**.

**Why:** Making documentation coverage a hard CI gate (not a lint warning) is a direct expression of the project's stated goal of minimizing friction for learners — undocumented public API is exactly the kind of gap that turns "Swahili-first, approachable" into "approachable only if you already know Rust idioms underneath." Note per [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md), **no CI pipeline exists at all yet** — this gate is specified but not automated; `pata thibitisha` today only checks 2 of the 6 things its own TODO comment says it should.

---

## 9.5 Casting and safety

**Question:** What happens when an explicit cast (`kama`) can fail, and how does `kama` interact with operator precedence?

**Resolution:** A fallible cast (e.g. `1000 kama Biti8`) returns **`T?`**, with the value `Hamna` on failure — the caller must handle nullability explicitly, no silent truncation or exception. `kama` binds **tighter** than arithmetic, so `a + b kama Namba` parses as `a + (b kama Namba)`.

**Why:** Making a failing cast produce `Hamna` rather than a panicked/UB truncation extends the same "explicit failure as data" principle from 9.1 to casting specifically — a demotion cast is exactly the kind of silent-data-loss operation that's caused real bugs in C-family languages, and forcing `T?` at the type level means the compiler, not runtime luck, catches an unhandled failure. The precedence rule (tighter than arithmetic) is a pure ergonomics decision to avoid surprising parses in the extremely common `x + y kama SomeType` pattern.

---

## 9.6 Memory strategy (Orodha allocation)

**Question:** What happens when a heap allocation (e.g. `Orodha::ongeza`) fails?

**Resolution:** In standard mode, an allocation failure the OS/allocator denies triggers an **Abort** — no `Tokeo` returned, failure is fatal. In embedded/strict mode (constrained environments, or explicitly configured), growth operations like `Orodha::ongeza` may instead return **`Tokeo<Tupu, Kosa>`**, turning memory exhaustion into a handleable Signal.

**Why:** This is a deliberate two-tier compromise rather than picking one policy universally. Forcing every single allocation site in ordinary application code to handle a `Tokeo` for out-of-memory would impose real ergonomic cost for a failure mode that, on a server/desktop target, is usually unrecoverable anyway (the OS is about to kill the process regardless). But on embedded/constrained targets, allocation failure is a routine, expected condition that must be handleable — so the mode is a target/configuration switch, not a language-wide constant, letting the same `Orodha` API serve both contexts without two separate collection types.

---

## 9.7 Chaguo vs. `T?`

**Question:** Are `Chaguo<T>` and `T?` different mechanisms or the same one?

**Resolution:** **One type, two spellings.** `Chaguo<T>` is the formal type with variants `Kuna(T)` and `Hamna`; `T?` is syntactic sugar for `Chaguo<T>`.

**Why:** Avoiding two parallel-but-distinct nullability mechanisms (the way some languages end up with both `Option<T>` and a separate nullable-type-annotation system that don't quite compose) means every API that returns `T?` is *actually* returning a `Chaguo<T>` underneath — pattern matching, `.angu(default)`, and every other `Chaguo` method work identically regardless of which spelling was used at the declaration site. The `?` spelling exists purely for ergonomics in common cases (function signatures, field types) without fragmenting the underlying type system.

---

## 9.8 Error propagation (`jaribu`, `?`)

**Question:** How does a `Tokeo`-returning call propagate its error to the caller?

**Resolution:** `jaribu` is the block/construct for error propagation; the `?` operator unwraps `SAWA(thamani)` or returns the `KOSA` variant to the caller directly, used with `Tokeo<T, E>`. (The spec explicitly left the exact surface syntax — `jaribu { ... }` block vs. `?` suffix — to be fixed at implementation time.)

**Why:** This mirrors Rust's `?` operator directly (a language whose error-handling ergonomics the spec elsewhere draws on) rather than inventing a novel propagation mechanism, keeping the "explicit failure as data" principle from 9.1 from becoming a burden of manual `linganisha`/unwrap boilerplate at every fallible call site. Per [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md), `jaribu`/`?` are implemented (Phase II), including the `Tokeo::Sawa`/`Tokeo::Kosa` Swahili variant naming this decision anticipates.

---

## 9.9 Attributes

**Question:** What do `#[jaribio]`, `#[sharti(...)]`, `#[kiunganishi]`, and `#[ndani]` do, and when are they resolved?

**Resolution:**
- `#[jaribio]` — discovered and run as unit tests by `pata jaribu`.
- `#[sharti(...)]` — conditional compilation; code included only when the condition holds.
- `#[kiunganishi]` — marks FFI declarations linking external C/C++ libraries.
- `#[ndani]` — optimization hint (e.g. inline).
- **Resolution order:** after AST construction, before or during codegen.

**Why:** Placing attribute resolution *after* the AST is built (rather than during parsing) keeps the parser itself attribute-agnostic — attributes are metadata annotations processed by dedicated pipeline passes (`#[sharti]`'s filter pass is the concrete, implemented example — see [Architecture](Architecture)) rather than special parser productions, which keeps adding a new attribute from requiring parser-grammar changes.

---

## 9.10 Ownership and borrowing

**Question:** What is Asili's default memory-safety model, and what are the canonical borrowing keywords?

**Resolution:**
- Every value has a single owner; assignment/argument passing **moves** by default unless the type implements `Nakala` (Copy). A moved-from binding cannot be used afterward.
- Canonical borrow keywords are **`azima`** (immutable) and **`azima_tenda`** (mutable); `&`/`&mut` are allowed shorthand.
- The underlying reference types are `Rejeo<T>`/`Rejeo_Tenda<T>`, which `azima`/`azima_tenda` desugar to.
- Aliasing: many immutable borrows, or one mutable borrow, never both at once.
- `tupa x` drops `x` deterministically and early; owned values drop at scope end regardless. Resources like `Faili`/`Mkondo` must release OS/hardware handles on drop.
- `Nakala`-implementing types may copy implicitly in limited contexts; everything else needs explicit `.nakala()`.

**Why:** This adopts Rust's ownership/borrowing model essentially wholesale — move-by-default, single mutable-XOR-many-immutable aliasing, deterministic drop — because it's the model that gets memory safety without a GC, which matters for the "embedded/systems-capable" half of the language's ambitions (see [Architecture](Architecture)'s memory-strategy section). Providing Swahili keywords (`azima`/`azima_tenda`) as the canonical spelling with `&`/`&mut` only as *shorthand* (not the other way around) keeps the Swahili-first design intact even for a concept borrowed directly from another language's syntax. Per [Data Shapes and Memory](Data-Shapes-and-Memory), the compile-time move-checker is implemented (`SEM040`–`SEM044`), but runtime reference semantics are not — the evaluator still clones everything, so this decision is enforced today only at the type-checking layer.

---

## 9.11 Concurrency

**Question:** 1:1 OS threads or M:N green threads? What values can cross a thread boundary? How does a spawned task return a value? How does a mutex lock/unlock?

**Resolution:**
- **1:1 scheduling**: one `tenda` spawns one real OS thread (`std::thread`), not an M:N scheduler.
- **Cross-thread values must be `Send`-safe**: `tenda` arguments and `fungo`-wrapped values are checked; `Kasha_GC<T>`, `Faili`, `Mkondo` (or anything transitively containing one) are rejected with `Tokeo(Kosa(...))`, never silently allowed.
- **`tenda`'s return value doesn't cross back through `subiri_tenda`** — that call only reports `Tokeo<Tupu, Neno>` (did the thread finish or panic). Results flow back via `njia` (channels) instead.
- **`fungo`'s `.funga()`/`.fungua()` are explicit, independent calls**, not a Rust-style scoped guard (Asili has no closures to scope a critical section with). `.pata()`/`.weka()` lock-act-unlock atomically in one call and are the safer default; calling `.fungua()` without a prior `.funga()` is a programming error, reported as a panic.

**Why:** 1:1 was chosen for **buildability**, explicitly not because it's the better model in the abstract: M:N needs a real runtime (per-green-thread stack growth, a scheduler, a task queue) that nothing in the codebase provided at decision time, and the spec's own implementation-time hedge committed to neither model. This is a "ship the buildable thing now, revisit only if 1:1's overhead is a demonstrated problem" decision, not a permanent architectural bet. The `Send`-safety check on `Kasha_GC`/`Faili`/`Mkondo` follows directly from those types' own designs (see [Data Shapes and Memory](Data-Shapes-and-Memory)): `Kasha_GC<T>` stays `Rc`-based and single-threaded rather than switching to `Arc`, so it genuinely cannot cross a thread boundary safely, and the decision here is to catch that at the `tenda` call site with a clean `Kosa` rather than require `unsafe impl Send` or produce undefined behavior. Per [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md), this entire section is **implemented** (Phase IV work done ahead of Phase II/III items) — including a new `SendValue` type (`core/evaluator/src/value/mod.rs`), a structural, compiler-checked `Send`-safe mirror of `Value`, built after discovering that `unsafe impl Send` would otherwise have been required and rejecting that route on soundness grounds.

---

## 9.12 HTTP-server-shaped stack (`Mkondo` listener, structured errors)

**Question:** Could Asili serve as an HTTP backend? If so, with what concurrency model, and what's the minimum stack that requires?

**Resolution:**
- **Listener concurrency model: bounded thread pool, not an async runtime.** `mkondo_tumikia`/`mkondo_tumikia_http` extend `sambamba`'s existing 1:1-OS-thread model (9.11) — a fixed number of long-lived worker threads, each running its own `accept()` loop on a shared listener — rather than introducing `tokio` (or any async runtime) as a second concurrency substrate alongside `tenda`/`njia`/`fungo`.
- **`mkondo_tumikia`/`mkondo_tumikia_http` block the calling thread forever**, joining every worker thread they spawn — no separate stop/handle mechanism in this pass.
- **The accept loop runs inside each worker thread**, not on a shared main thread — the accepted socket is constructed and consumed entirely within one thread and never needs to cross a `SendValue` boundary (unlike `tenda`'s spawned-function arguments).
- **`EvalError::Coded` is additive, not a restructure.** A new `Coded { kind: ErrorKind, message }` variant was added alongside the six pre-existing `EvalError` variants, which stay untouched. `ErrorKind` (`BadInput`/`NotFound`/`Conflict`/`Internal`/`Unavailable`) is deliberately transport-agnostic — `EvalError` is used by the REPL/CLI too, not only an HTTP layer — with a fallback mapping every pre-existing variant to `Internal`.
- **TLS via `rustls`**, not `native-tls` — pure Rust, avoids a system OpenSSL dependency that would complicate the WASM/cross-compile story. `MkondoHandle` became `Option<MkondoStream>` (an enum over plain/TLS streams, not a second `Value` variant) so `.soma()`/`.andika()`/`.funga()` stayed unchanged — TLS-transparent to `kazi_jina`. A TLS handshake failure drops only that connection, not the worker thread.
- **HTTP/1.1 framing via `httparse`**, as a **separate entry point** (`mkondo_tumikia_http`), not a mode flag on `mkondo_tumikia` — the two `kazi_jina` contracts (`Mkondo -> Tupu` vs. `OmbiHttp -> JibuHttp`) are genuinely incompatible. Explicitly **not** implemented: chunked `Transfer-Encoding` (rejected with `501`), pipelining, `Expect: 100-continue`, HTTP/2.

**Why:** the bounded-thread-pool decision was made specifically to avoid taking an implicit position on how `sawia`/`subiri` (9.11's deferred item, still fully unstarted) eventually gets its own runtime — introducing `tokio` here would have meant building a second, differently-shaped answer to the exact "which values can safely cross a thread boundary" question `SendValue` already answers for `tenda`. The tradeoff is real and documented, not hidden: a fixed-size pool's ceiling is hundreds of concurrent connections, not tens of thousands — accepted for a v1 that reuses existing, already-tested primitives over a rewrite, revisit only with real usage data. The whole stack was built in dependency order — JSON codec first (a request/response body needs *some* wire format), then structured errors, then the listener/pool, then TLS, then HTTP framing on top — see [docs/design/http-server-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/http-server-design.md) for the connecting narrative and [Networking and HTTP](Networking-and-HTTP) for the full usage-level writeup. Implemented in full per this resolution — see that page's status table.

---

## Deferred (not yet resolved)

The ownership/borrowing *language surface* is fixed (9.10); concurrency's scheduling model and cross-thread rules are fixed (9.11). What's still open:

- The internal borrow-checker **algorithm** (as opposed to the syntax surface, which is decided).
- Whether a future higher-throughput scheduler should move from 1:1 to M:N, if 1:1 proves insufficient under real workload.
- Full async runtime semantics for **`sawia`**/**`subiri`** (these require an executor/runtime that doesn't exist yet).

## Implications

- **`expr kama T` when fallible has type `T?`, not `T`.** Callers must handle `Hamna` — this is 9.5's resolution applied concretely.
- **`Tokeo` vs. `T?`, when to use which:** `Tokeo<T, E>` for operations that can fail with a *reason* (I/O, parsing); `T?` for "value or absent" (failed cast, missing env var). This is the practical decision rule that falls out of 9.1 and 9.7 together.
- The Signal table's bitwise/shift vocabulary (`sogeza_kushoto`, `sogeza_kulia`, `na_biti`, `au_biti`, `xor_biti`, `siyo_biti`) is normative, per 9.2.
