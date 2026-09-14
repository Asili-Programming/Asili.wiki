Normative source: [docs/design/implementation-status.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/implementation-status.md) and [docs/spec/07-execution-and-roadmap.md](https://github.com/victorKariuki/Asili/blob/main/docs/spec/07-execution-and-roadmap.md)

`implementation-status.md` is the authoritative, code-verified checklist — it explicitly supersedes an older phase-status doc, and every claim in it "was checked directly against the code, not assumed from earlier docs." This page mirrors its phase checklist. If the two sources ever disagree, trust `implementation-status.md`.

## Not done yet (quick reference)

- **Registry/git package fetching** — `pata ongeza` writes to `pata.toml`/`pata.lock` but fetches nothing; no HTTP client exists in `pata-package`. Path dependencies and locally-vendored versions work; nothing else does.
- **`Mfululizo<T>`** — blocked on real reference semantics (see Phase III), deliberately not given an `Rc`-based stopgap.
- **Full borrow checker (runtime backing)** — the semantic analyzer enforces move/borrow rules at compile time (SEM040–044); the evaluator still clones everything (`eval/expr.rs:217`'s `BorrowImm`/`BorrowMut` TODO). No actual aliasing exists at runtime.
- **Self-hosting** — not started, gated on the borrow-checker work above.
- **DAP (debugger)** — not started.
- **`kiungo` (FFI)** and **`syscall`** — both documented stubs (Phase IV).
- **Real bytecode VM** — `.asb` is a bincode-serialized AST re-interpreted by the tree-walk evaluator, not real bytecode; a separate bytecode VM (`bytecode.rs`/`tir.rs`) exists but is incomplete and nothing in `pata jenga`'s default pipeline emits it.
- **CI pipeline** — none exists (`.github/workflows/` is untracked as of this writing — confirmed absent when `implementation-status.md` was written).
- **Trait-object/dyn dispatch** — deliberately out of scope; `Sifa` disambiguates method dispatch and gates completeness, not a generically-typed "any Sifa" value.

---

## Phase I — Catalyst (core interpreter)

- [x] Lexer, parser, semantic analysis, evaluator, diagnostics
- [x] `umbo`/`shughuli ya` (structs + methods) — a method's first parameter must be literally named `self`, typed with the struct: `kazi f(self: T, ...)`
- [x] Orodha index `expr[index]`, Kamusi (`kamusi_tupu()`/`.ingiza`/`.pata`), Jozi (`jozi(a,b)`), Herufi casts, `linganisha` pattern matching on structs/Jozi/enums
- [x] `vunja`/`endelea`/`lebo` (break/continue/labeled loops)
- [x] `Seti<T>` — `HashSet<MapKey>`-backed set, `seti(...)`/`seti_tupu()`, always in scope via `msingi`
- [x] `Namba_Kuu`/`Namba_Sahihi` — `num-bigint`/`bigdecimal`-backed big-int/big-decimal types. `namba_kuu_kutoka(neno)`/`namba_sahihi_kutoka(neno)` (via `leta hisabati`); infallible widening from `Namba`, fallible narrowing back (`Chaguo<Namba>`). Mixed arithmetic auto-widens; two `Namba_Kuu` operands stay in exact integer arithmetic rather than promoting to decimal
- [ ] `Mfululizo`, full borrow checker — **Phase III, not started**

## Phase II — Synthesis (LSP, Wasm, tooling)

- [x] `linganisha`, `jaribu`/`?`, `Sifa` (traits), `Jumla<T>` (enums as a real `Value` variant — the implemented keyword is `jenum`; `Jumla<T>` is the spec's name for the concept, see [Data-Structures](Data-Structures)), `#[jaribio]` (test runner)
- [x] `#[sharti(lengo = "...")]` conditional compilation — predicate parser + pipeline filter pass; `pata.toml [jenga] lengo` / `pata jenga --lengo` select the build target. Known gap: only the `target` key is recognized (`#[sharti(os = "linux")]` is rejected as `SHA001`, not silently ignored); no statement-level gating, no negation; `driver/wasm` doesn't run the filter.
- [x] Pakiti/Moduli — `pata-package` crate wired into `pata-cli` (real lockfile, SHA-256 checksums); path dependencies and locally-vendored version dependencies resolve. **Registry/git fetching is not implemented** — no registry backend exists, out of scope until one does.
- [x] Wasm — `driver/wasm` builds for both `wasm32-unknown-unknown` (browser, `wasm-browser` feature, `console.log`/`console.error` via wasm-bindgen) and `wasm32-wasip1` (WASI, `wasm-wasi` feature, using `std`'s native WASI support directly). Multi-module `leta` resolves via `run_bundle` (in-memory bundler). Verified with real execution under Node's WASI loader and wasm-bindgen JS glue. Known gap: no cycle detection.
- [x] `Kasha_GC<T>` — opt-in (`leta kasha_gc`) reference-counted wrapper (`Rc<RefCell<Value>>`). Sharing via `.shirikisha()` (explicit, like Rust's `Rc::clone` — plain `weka b = a` still moves). Not a tracing/cycle-collecting GC — a self-referential `Kasha_GC<T>` leaks, by design.
- [x] Mwalimu (LSP) — substantially more built than its own design doc used to claim: completion, goto-def, references, rename, workspace symbols all exist, not just diagnostics/hover.
- [x] `Faili`/`Mkondo`/`Kumbukumbu<T>` — resource handles, previously spec'd but entirely unimplemented until this phase. `Faili`/`Mkondo` close their OS handle on scope exit via a real `Drop` impl on the handle wrapper (not an `Env`-level hook — `Env::pop_scope` bypasses `Env::drop`). Not opt-in — available via `leta faili`/`leta mfumo` (`Kumbukumbu<T>` always in scope via `msingi`), unlike `Kasha_GC<T>`. Satisfy `Inasomeka`/`Inandikika` by fiat, not via a checked `impl`.
- [x] **Sifa (traits) — method-signature completeness.** `TraitDecl` carries real method signatures (`sifa X { kazi f(self: Self) -> T }`); every `shughuli ya Target kwa/: Trait` is checked against that list (`SEM105` on a missing/mismatched method). Deliberately no trait-object/dyn dispatch. Fixed a real bug found along the way: the `kwa`-keyword impl syntax had `target`/`trait_name` swapped, so `kwa`-style trait impls never dispatched at all (the `:`-colon syntax was always correct). `Inasomeka`/`Inandikika` are seeded built-in traits (like `Chaguo`/`Tokeo`); `Faili`/`Mkondo` satisfy them by fiat since builtin `ValueType`s dispatch through hardcoded Rust match arms that never reach the `module.impls` lookup.
- [ ] DAP (debugger) — not started

## Phase III — Resolution (self-hosting, borrow checker)

Decision made, implementation not started. Two distinct goals bundled together: self-hosting (a compiler for Asili, written in Asili) and a runtime-enforced borrow checker (moves/borrows that actually affect program behavior, not just static diagnostics) — separable pieces of work with different blockers, per [phase3-self-hosting-borrow-checker-design.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/phase3-self-hosting-borrow-checker-design.md).

- [x] **Per-character string indexing** — `Neno.herufi_kwa(i) -> Chaguo<Herufi>`, grapheme-indexed (matching `.urefu()`'s counting). This was the one genuinely missing piece of string-manipulation coverage; `.urefu()`/`.biti_ngapi()`/`.kata()`/`.gawanya()`/`.badilisha()`/`.tafuta()` already existed.
- [x] **Lifetime-inference strategy decided**: region-based inference with a narrow, named-region (`muda M`) annotation surface, required only for the two cases the spec already names as needing explicit annotation: `Rejeo`/`Rejeo_Tenda` stored in `umbo` fields, and function returns whose reference lifetime isn't inferable from a single parameter. Proposed syntax (not yet implemented):
  ```asili
  umbo Kiashiria_kwa<muda M> {
      thamani: Rejeo<Namba, M>
  }

  kazi kubwa_kuliko<muda M>(a: Rejeo<Namba, M>, b: Rejeo<Namba, M>) -> Rejeo<Namba, M> {
      ikiwa (jaribu a) > (jaribu b) { rejesha a } vinginevyo { rejesha b }
  }
  ```
  Everything else (a borrow created and used entirely within one function body, including passed into nested scopes/loops/non-storing calls) is inferred with no annotation, from the existing scope-tree structure the analyzer's `Binding` tracking already has.
- [ ] **Runtime reference semantics — not implemented.** The semantic analyzer already tracks per-binding `moved`/`mut_borrowed`/`imm_borrows` (`core/parser/src/semantic/analyzer.rs`'s `Binding` struct) with real diagnostics (SEM040–044) — a working compile-time move-checker. The evaluator still clones everything regardless (`eval/expr.rs:217`'s `BorrowImm`/`BorrowMut` TODO). No `Muda_wa_Kuishi` (lifetime) type exists anywhere in the AST — not even a stub variant. `SEM120` flatly rejects any function that returns a reference ("lifetime inference not yet implemented").
- [ ] **`Mfululizo<T>`** — deliberately not given an `Rc`-based stopgap (considered and rejected) since it's the natural first user of real reference semantics once that lands.
- [ ] Self-hosting itself (a lexer/parser/analyzer written in Asili) — not started, gated on the two items above.

## Phase IV — Nguvu (LLVM, embedded, concurrency, FFI)

Partially started — concurrency landed ahead of the spec's own phase placement.

- [x] **Concurrency (`tenda`/`njia`/`fungo`) — implemented**, despite the spec's Phase IV placement (kept under Phase IV here to match the spec's phase numbering; it's the one out-of-order exception). 1:1 OS-thread model (`std::thread`), not M:N green threads — a deliberate, recorded decision, not a stopgap. A spawned function's return value does not cross back through `subiri_tenda` (`Tokeo<Tupu, Neno>` only — success/panic); results flow through `njia`. `Kasha_GC<T>`/`Faili`/`Mkondo` are rejected from crossing the thread boundary at all (checked recursively) via a new `SendValue` type — a structural, compiler-checked `Send`-safe mirror of `Value`, chosen over `unsafe impl Send` on soundness/maintenance grounds. `fungo`'s `.funga()`/`.fungua()` needed `parking_lot`/`lock_api` for real manual lock/unlock spanning two separate calls.
- [ ] **`syscall`** — raw syscall stub (`core/evaluator/src/builtins/syscall.rs`), callable from anywhere via `leta syscall` with no `wazi`-block gating, even though the spec positions raw hardware/syscall access as `wazi`-only. Always returns `Anuani(0)` today; needs a gating decision before real dispatch is implemented.
- [ ] `kiungo` (FFI) — documented stub: `core/evaluator/src/builtins/kiungo.rs` unconditionally returns `Err` from both exported functions, `TODO(Phase IV)` re: `libloading`. Correctly scoped to this phase.
- [ ] Real bytecode — `.asb` is a bincode-serialized AST `Module`, re-interpreted via the tree-walk evaluator at "run" time, not real bytecode. A separate, incomplete bytecode VM (`bytecode.rs`, `tir.rs`) exists with a documented TODO trail of missing opcodes, but nothing in `pata jenga`'s default pipeline emits `format=bytecode`.

---

## HTTP/WASM production-readiness track (parallel to the phase roadmap)

Not part of the spec's Phase I–IV numbering — a separate track answering a different question ("could Asili serve as an HTTP backend?") that started from a live architecture discussion and a direct source-verified gap survey, then closed every gap it found. See [Networking and HTTP](Networking-and-HTTP) for full usage detail and [Design Decisions §9.12](Design-Decisions#912-http-server-shaped-stack-mkondo-listener-structured-errors) for the resolved decisions.

- [x] **`pata nadhifu` formatter rewrite** — the only carryover item from an earlier, separate gap-closure pass; see [Formatting and Linting](Formatting-and-Linting).
- [x] **`Value` ↔ JSON codec** — `kwa_json`/`kutoka_json`.
- [x] **Structured `EvalError`** — `EvalError::Coded { kind, message }`, additive.
- [x] **Bounded `njia`** — `njia_na_kikomo`, alongside the existing unbounded `njia()`.
- [x] **`Kasha_GC<T>` weak references** — `kasha_gc_dhaifu`/`.imarisha()`.
- [x] **`Mkondo` listener + bounded worker pool** — `mkondo_sikiliza`/`mkondo_tumikia`. Bounded thread pool, not an async runtime — see the "why" in Design Decisions §9.12.
- [x] **TLS** — `tls_sanidi`, via `rustls`.
- [x] **HTTP/1.1 framing** — `mkondo_tumikia_http`, via `httparse`. Explicitly not implemented: chunked `Transfer-Encoding`, pipelining, `Expect: 100-continue`, HTTP/2.

Every item verified live against the compiled `pata-cli` binary with a real client (not just the test suite) — `examples/mkondo_server/` and `examples/http_server/` are the runnable proofs.

---

## What's not on the phase roadmap but matters before "production ready"

Found by directly auditing the code, not from the spec — see [Production Readiness](Production-Readiness) for the full toolchain-scoped writeup:

- No CI pipeline exists at all.
- Semantic-analyzer test coverage is thin — 1 of 51 `SEM0xx` diagnostic codes has a test that deliberately triggers and asserts it; the cross-module-aware entry point `pata-cli` actually uses (`semantic_check_with_env_and_modules`) has zero direct test callers.
- `pata-lint`'s rules are thinner than they look (LINT201's over-counting bug was found and fixed this cycle; the rest haven't had equivalent scrutiny).
- `pata thibitisha` originally checked 2 of 6 documented things; trait-completeness and FFI-signature-safety checks have since been added for real (see Production Readiness page).
- `pata nadhifu` (formatter) is a line-level text transform, not AST-based — can corrupt string literals containing `{`/`}`/`,`.

## Recommended order of work (per implementation-status.md, not yet started)

1. Fix the decimal-literal lexer bug (already re-verified as not reproducing, but tracked historically).
2. Stand up CI — `cargo test --workspace`, `pata-lint` across `examples/`, `pata jenga` on every example project, on every push/PR.
3. Semantic-analyzer test sweep targeting the ~50 untested `SEM0xx` codes; natural occasion to split up `analyzer.rs` (~1650 lines) and `parse.rs` (~1380 lines).
4. Two small, known-but-not-fixed analyzer gaps (builtin-method-call fallback silently returns `Unknown` for typos; generic constructors like `kamusi()`/`kosa()`/`kasha_gc_unda()` don't propagate argument types the way `orodha`/`jozi`/`chaguo` do).
5. Defer Phase III until per-character string indexing is added (done) and a lifetime-inference strategy is decided (done) — both prerequisites are now satisfied per the checklist above.
6. Lower priority: DAP, a one-command install script, a broader example set (most of the 11 current examples are single-feature fixtures; `examples/astar` is the one realistic exception).
