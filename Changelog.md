# Changelog

Full history: [CHANGELOG.md](https://github.com/victorKariuki/Asili/blob/main/CHANGELOG.md) and [docs/spec/CHANGELOG.md](https://github.com/victorKariuki/Asili/blob/main/docs/spec/CHANGELOG.md)

This page summarizes the implementation changelog (repository/tooling) and the separate spec changelog (language specification). It is a condensed pointer, not a replacement — see the two files above for the complete, unabridged history.

## Latest: Unreleased

Per `CHANGELOG.md`'s `[Unreleased]` heading — a combined formatter-rewrite + HTTP/WASM production-readiness track, not yet version-tagged.

### Fixed

- **`pata nadhifu`** — replaced the naive `String::replace`-based formatter with a real token-stream pretty-printer. Fixes the bug class the old implementation had: string/char literals containing `{`/`}`/`,` were previously mangled by layout rules meant for real syntax. Comments (`#`/`//`) are now preserved instead of silently discarded. Blank lines between top-level declarations are preserved as exactly one blank line. See [Formatting and Linting](Formatting-and-Linting).

### Added

- **`Value` ↔ JSON codec** — `kwa_json(thamani) -> Tokeo<Neno, Neno>` / `kutoka_json(neno) -> Tokeo<Kamusi<Neno, Unknown>, Neno>`. Rejects resource handles and concurrency primitives (no JSON representation) with a clear error; guards against unbounded recursion on adversarial input.
- **Structured `EvalError`** — new `EvalError::Coded { kind: ErrorKind, message }` variant (`ErrorKind`: `BadInput`/`NotFound`/`Conflict`/`Internal`/`Unavailable`), additive alongside the six pre-existing variants.
- **`njia_na_kikomo(kikomo: Namba)`** — a bounded-channel constructor alongside the existing unbounded `njia()`; `.tuma()` blocks once `kikomo` unread items are buffered.
- **`kasha_gc_dhaifu(kgc) -> Kasha_GC_Dhaifu<T>`** (downgrade) / **`.imarisha() -> Chaguo<Kasha_GC<T>>`** (upgrade) — a weak-reference escape hatch for `Kasha_GC<T>`'s lack of a cycle collector.
- **`mkondo_sikiliza`/`mkondo_tumikia`** — a TCP listening socket and a bounded worker-thread pool to serve it. Extends the existing 1:1-OS-thread model rather than introducing an async runtime.
- **TLS** — `tls_sanidi` + `mkondo_tumikia`'s optional 4th (`tls: Chaguo<TlsUsanidi>`) parameter, via `rustls`.
- **HTTP/1.1 framing** — `mkondo_tumikia_http`, a separate entry point alongside the raw-bytes `mkondo_tumikia`, via `httparse`. New `Mkondo` method `.soma_bailisi(kikomo: Namba)` (one bounded, non-EOF-seeking read) — the prerequisite this needed, since `.soma()`'s read-to-EOF semantics can't support HTTP/1.1 keep-alive.

New `examples/mkondo_server/`, `examples/http_server/`. Full detail: [Networking and HTTP](Networking-and-HTTP), [CHANGELOG.md § Unreleased](https://github.com/victorKariuki/Asili/blob/main/CHANGELOG.md#unreleased).

## 0.3.0

The current version per `CHANGELOG.md`'s `[0.3.0]` heading (landed in the `feat: Faili/Mkondo/Kumbukumbu, real trait completeness, Seti, Namba_Kuu/Sahihi, concurrency (0.3.0)` commit).

### Added

- **`pata thibitisha --kiwango-cha-jaribio <0-100>`** — optional test-coverage-ratio gate (percent of `#[jaribio]` test functions relative to public `kazi`); not enforced unless passed.
- **`Faili`/`Mkondo`/`Kumbukumbu<T>` resource-handle types** — previously spec'd but entirely unimplemented. `faili_fungua`, `mkondo_unganisha`, `kumbukumbu_unda` return handles with `.soma()`/`.andika()`/`.funga()`/`.pata()`. Handles close their underlying OS resource automatically on scope exit via a real Rust `Drop` impl, not just on explicit `tupa`/`.funga()`.
- **Sifa (traits) now carry real method signatures and a completeness check** — previously nominal-only (a trait's body was discarded at parse time). Every `shughuli ya Target kwa Trait` / `shughuli ya Target: Trait` impl is now checked against the trait's required methods; a gap raises diagnostic `SEM105`. `Inasomeka`/`Inandikika` are now real built-in traits. No trait-object/dyn-dispatch — deliberately out of scope.
- **`Seti<T>` (set)** — full `HashSet`-backed implementation (`seti(...)`, `.ongeza()`, `.ondoa()`, `.ina()`, `.urefu()`, `.orodha()`, `.clona()`). Previously type-recognized only, with zero runtime backing.
- **`Namba_Kuu` (arbitrary-precision integer) / `Namba_Sahihi` (arbitrary-precision decimal)** — `num-bigint`/`bigdecimal`-backed. Constructed only via `namba_kuu_kutoka`/`namba_sahihi_kutoka` or casts (no literal syntax by design). Previously type-recognized only.
- **`Neno.herufi_kwa(i) -> Chaguo<Herufi>`** — character at a given grapheme position, closing a real gap where `.kata()`'s byte-range slicing could split a multi-byte character.
- **Concurrency: `tenda`/`njia`/`fungo`** (via `leta sambamba`) — replaces a previous non-functional stub under mismatched names. 1:1 OS-thread model: `tenda(...)` spawns a real `std::thread`; `subiri_tenda(id)` reports only success/panic (`Tokeo<Tupu, Neno>`) — actual return values travel back via `njia` channels instead. `fungo(v)` wraps a value behind a mutex. `Kasha_GC<T>`/`Faili`/`Mkondo` are rejected from crossing the thread boundary, checked recursively (required a new `SendValue` structural-Send mirror type rather than `unsafe impl Send`).
- Decided the borrow-checker lifetime-inference strategy (region-based inference with named-region annotations for two structural-boundary cases) — a design decision, not yet an implementation.

### Fixed

- `shughuli ya Target kwa Trait { ... }` (the `kwa`-keyword trait-impl syntax) never actually dispatched its methods — `target`/`trait_name` were swapped in the parser for this syntax specifically. The `:`-colon syntax was always correct.
- `pata thibitisha`'s doc-coverage check was incorrectly flagging the newly-seeded `Inasomeka`/`Inandikika` traits as missing documentation.
- `mfumo::sikiliza_ishara`/`rejesha_ishara` had a return-type contract violation on non-Unix platforms (declared `Tupu`, actually returned `Tokeo`); both platforms now consistently return `Tokeo<Tupu, Neno>`.

Full entry with all technical detail: [CHANGELOG.md § 0.3.0](https://github.com/victorKariuki/Asili/blob/main/CHANGELOG.md#030).

## Prior versions (condensed)

### 0.2.1

- **Bilingual REPL help docs**: `docs/repl/` split into `sw/` (Swahili, default) and `en/` (English) topic trees; new `?lugha en`/`?lugha sw` REPL command switches which tree is read.
- Fixed `pata/runner` reading the old `artifact=` manifest key instead of the renamed `kilele=`.
- A sweep of genuine Swahili grammar/semantic-accuracy fixes across CLI messages, LSP CodeLens text, package-manager terminology, and REPL docs (not just leftover English) — e.g. `pata-package`'s "Mtaa" (neighborhood) renamed to "Mwanachama" (member) to correctly mean "workspace member."

### 0.2.0

- **Msingi (prelude)** gained constructors (`tokeo`, `kosa`, `chaguo`, `kamusi`) and type methods across `Chaguo`/`Tokeo`/`Kamusi`.
- New stdlib modules: `runtime`, `syscall`, `kiungo`, `sambamba` (stubs at this point); `mfumo` signal handling.
- **`#[sharti(target = "...")]` conditional compilation** and `pata.toml`'s `[jenga] lengo` build-target selection.
- **`pata-package` wired into the CLI** — real SHA-256 checksums, `pata.lock`, vendored dependency cache.
- **Wasm driver real I/O** — `wasm-browser` and `wasm-wasi` Cargo features; multi-module `leta` resolution in Wasm.
- **`Kasha_GC<T>`** (managed memory, opt-in `leta kasha_gc`) — reference-counted shared wrapper over the default ownership model.
- **Breaking changes**: `Tokeo::Ok`/`Err` → `Tokeo::Sawa`/`Kosa`; `Chaguo::Some` → `Chaguo::Kuna`; `#[sharti(target=...)]` key renamed to `lengo`; build output directory renamed `target/` → `kilele/`; CLI flags became Swahili-only (no English fallback); `.build.manifest` keys renamed to Swahili; diagnostic `stage` tags renamed to Swahili.
- A long list of correctness fixes: boolean-to-string casts, module-level `thabiti` constants not being bound at runtime, division-by-zero now producing IEEE-754 `Ukomo`/`Siyo_Namba` instead of panicking, struct/`Jozi` destructuring not binding at the semantic layer, list index-assignment unimplemented for `Orodha`, `Tokeo::Ok`/`Chaguo::Some` patterns not matching builtin-produced values, and more — see the full file for the complete list.

### 0.1.0 (initial implementation)

- Core: lexer, parser, semantic analysis, evaluator, diagnostics.
- CLI (Pata): `jenga`, `jaribu`, `njozi`, `nadhifu`, `thibitisha`, `mwalimu` (LSP).
- Stdlib (built-in): msingi, mfumo, majira, matumizi, faili, hisabati.
- Types: `Namba`, `Neno`, `Ukweli`, `Tupu`, `Hamna`, `Chaguo`, `Tokeo`, `Orodha`, `Kamusi`, `Jozi`, `Struct`, `Wakati`, `Herufi`, bit-width casts.
- Control flow: `ikiwa`/`au_ikiwa`/`vinginevyo`, `wakati`, `kwa`, `linganisha`, `vunja`/`endelea`, `jaribu`/`?`.

## Specification changelog

The language specification (`docs/spec/`) has its own changelog, tracking normative spec changes independently of implementation changes — the two often move together but aren't the same document. Recent (`Unreleased`) spec entries mirror 0.3.0's implementation work directly:

- **9.11 Concurrency** added to resolved decisions — the 1:1 OS-thread model, cross-thread value rules, `tenda`/`njia`/`fungo` contracts.
- **Standard library spec** filled in real signatures for `tenda`/`subiri_tenda`/`njia`/`fungo` and for `Faili`/`Mkondo`/`Kumbukumbu<T>` (previously prose-only or "defined at implementation").
- **Type system spec** updated for Sifa's real completeness check (`SEM105`) and the no-dyn-dispatch scope boundary; `Seti<T>` marked implemented; `Mfululizo` still blocked pending the borrow-checker lifetime decision.

Earlier spec milestones, per `docs/spec/CHANGELOG.md`:

- **1.1** — advanced control flow (`linganisha`, `vunja`, `endelea`, `lebo`), error propagation (`jaribu`, `?`), abstraction (Sifa, generics), memory/references, data shapes (`Chaguo<T>`, `Mfululizo`, `Jozi`, `Seti`), modules, concurrency primitives spec'd (async deferred), macros and system attributes.
- **1.0** — initial specification: philosophy, EDP, architecture, syntax, type system, standard library, tooling, execution pipeline, memory strategy, contribution workflow, resolved decisions 9.1–9.6.

## See also

- [Roadmap](Roadmap) — phase-by-phase implementation status (broader than just recent changes).
- [Production Readiness](Production-Readiness) — current known gaps.
- [Design Decisions](Design-Decisions) — the resolved-decisions doc in wiki form.
