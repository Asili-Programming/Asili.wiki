# Changelog

Full history: [CHANGELOG.md](https://github.com/Asili-Programming/Asili/blob/main/CHANGELOG.md) and [docs/spec/CHANGELOG.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/CHANGELOG.md)

This page summarizes the implementation changelog (repository/tooling) and the separate spec changelog (language specification). It is a condensed pointer, not a replacement — see the two files above for the complete, unabridged history.

## Latest: Unreleased

A large batch since 0.5.0, mostly closing out real gaps that earlier releases shipped as
"module exists but nothing calls it" — this round wires most of them in for real.

**Repository moved** to the `Asili-Programming` organization: <https://github.com/Asili-Programming/Asili>, API docs at <https://asili-programming.github.io/Asili/>. Old `victorKariuki/Asili` links redirect; the old Pages address does not. The VS Code extension and the browser playground moved to their own repositories, [asili-vscode](https://github.com/Asili-Programming/asili-vscode) and [asili-playground](https://github.com/Asili-Programming/asili-playground); `make install-ext` and the TypeDoc docs went with the extension.

### Added — now genuinely usable

- **ESP32 device target and hardware `ubao`** — strict functions compile to Xtensa LX6 objects;
  ESP-IDF firmware can use Asili's `#[wazi] kuu`, GPIO pins and real-time clock/wait functions.
  See [CLI Reference](CLI-Reference) and [Hardware and Data](Hardware-and-Data).
- **Virtual board `ubao`** ([Standard Library](Standard-Library#ubao-virtual-board)): pins and a clock in the
  host (`ubao_andika`, `ubao_soma`, `ubao_subiri`, `ubao_saa`), with scripted pin levels and an event
  for each step. The browser playground draws the board from those events.
- **`#[wazi]` grant**: `syscall` and the board's pin calls can only be called from a function marked
  `#[wazi]` (SEM121); a `#[wazi]` function may not also be `#[salama]` (SEM122). The `wazi { ... }`
  block form is not in the language yet.

- **Generated API docs published to GitHub Pages** — `cargo doc` (rustdoc) + TypeDoc for the VS
  Code extension, rebuilt on every push to `main` at <https://victorkariuki.github.io/Asili/>.
  See [Contributing](Contributing#api-documentation).
- **`pata ongeza --git <url>`** — real dependency fetching for the first time. Clones via `git2`
  into `.asili/packages/<lib>/`, computes a real SHA-256 content hash, records `{ git = "...",
  version = "..." }` in the manifest.
- **`pata jenga` verifies vendored dependency content hash against `pata.lock`** before building
  — the lockfile's actual tamper-detection property, which previously only ever got *written*,
  never re-checked.
- **Real semver constraint solving + transitive resolution + conflict detection** —
  `Resolver::resolve` no longer locks whatever version string it's given verbatim; a registry
  package's own transitive deps are walked breadth-first, and an unsatisfiable constraint set
  across direct + transitive dependents fails with a named conflict instead of silently
  overwriting a lock entry.
- **Real local + hosted/remote package registry** — `pata_package::LocalRegistry` does real disk
  I/O (file-based index at `.asili/registry/`); a new `remote_registry` module fetches a
  static-file HTTP index (Cargo alternative-registry RFC minimum surface) and verifies a
  downloaded tarball's SHA-256 before extracting.
- **Workspace manifest unified onto `pata.toml`, `Asili.toml` retired** — `[eneo-kazi]` /
  `wanachama = [...]` is now the one way to declare workspace membership, one manifest format for
  both leaf and workspace-root projects. `pata njozi --workspace` scaffolds the unified shape.
- **`pata jenga --workspace-info`** — the previously-dead `Workspace::open` code path, now
  reachable.
- **`pata jaribu`**: `--json` (structured output), `--nyuzi-za-jaribio <n>` (parallel execution),
  `--muda <sekunde>` (per-test timeout, thread-joined via `recv_timeout` — no forced kill, Rust
  has no safe thread-cancellation API), `--chanjo` (real line-level coverage, not just a
  static function-name check), `#[kabla]`/`#[baada]` setup/teardown fixtures.
- **`pata ondoa <lib>`** — the missing counterpart to `pata ongeza`.
- **`pata nadhifu --diff`** and **`pata nadhifu`/`pata thibitisha --json`** — unified-diff
  preview mode; structured JSON output for both. `thibitisha` restructured from fail-fast to
  accumulate-and-report (every check always runs; one invocation surfaces every problem).
- **`pata thibitisha` type-stability check** — diffs current public signatures against the
  highest `v<semver>` git tag, now actually wired into `run()` and auto-discovering the tag
  (previously real logic with zero callers).
- **`pata-lint`**: `LINT301` (unused local variables) is real logic now, not a no-op placeholder;
  `LINT203` (unused import) does real per-name usage detection instead of a
  has-imports-and-zero-functions heuristic that had nothing to do with actual usage;
  `[lint.rules]` `pata.toml` config (severity overrides, `LINT101`'s line-limit) is wired into
  both the CLI and the LSP's diagnostics pipeline.
- **`pata-fmt`**: `[fmt]` `pata.toml` config's `indent_style`/`indent_width` are wired in
  (`line_width`/wrap-points still isn't — `Printer` has no line-length tracking yet, documented
  as a real remaining gap, not silently claimed done).
- **LSP inlay hints and code actions, for real** — inlay hints previously built every hint with
  an empty label (rendered as nothing); now runs the same scope-resolution walk semantic tokens
  use and renders a real `": <Aina>"` label. Code actions' `LINT202` fix previously matched an
  English message prefix that never matched the rule's real Swahili message, so it silently
  never fired; now matches for real, plus a working `LINT203` "remove the import line" fix.
- **Mwalimu (LSP) partial incremental re-resolution** — file-change invalidation is now scoped to
  the affected project root (not the entire cross-file cache on any watched-file event), plus a
  content-hash-keyed diagnostics cache that skips recompute on a same-text edit event. Not full
  salsa-style per-file recomputation yet.
- **`pata-dap`**: DAP (Debug Adapter Protocol) server, protocol layer complete against
  `initialize`/`launch`/`setBreakpoints`/`configurationDone`/`continue`/`stackTrace`/`scopes`/
  `variables`/`threads`/`disconnect`. **Real step-through debugging now exists** —
  `asili_evaluator::debug_hook::RealDebugHook` (not just the protocol-testing `MockHook`) is
  called into from the interpreter's own statement-execution loop, genuinely pausing at
  breakpoints. See [Architecture](Architecture#pata-tooling-breakdown).
- **`pata/cli` integration test building every `examples/` project with zero diagnostics** — the
  real gap the production-readiness doc's item 5 named (`pata`'s own suite had no test that
  builds every example, so a resolver/semantic-checker/formatter regression could ship silently).
- **`pata jenga --muda`** — phase-latency timings after a successful build.
- **Extracted `pata-core`** (new crate) — the module resolver and `.asi` interface registry, now
  shared by both `pata-cli` and `pata-lsp` instead of the LSP maintaining a smaller, independent
  reimplementation.
- **Browser playground example** (`examples/playground`) — edits and runs Asili client-side via
  `driver/wasm`'s `wasm-browser` build, no code sent to a server.

### Fixed

- **Sudoku benchmark portability** — falls back to the host runner if the musl Rust target is
  installed but its cross-compiler is missing.
- `asili-evaluator`'s `wasm32-unknown-unknown` (browser) build — a stale `getrandom` feature pin
  broke it after the `rand` 0.10 upgrade; found while building the playground example.
- `pata-fmt`'s tab-indent mode had a latent spurious-extra-space bug, only surfaced once
  `FormatterConfig` was actually wired in and could reach the tabs code path.

### Added, but still not wired in (real code, real tests, no real caller yet)

- `pata_fmt::config::FormatterConfig::line_width` — parsed and tested, genuinely inert (see
  above).
- `pata_package::VersionConstraint` (`constraints.rs`) — superseded by `Resolver::resolve`'s own
  direct `semver::VersionReq` parsing rather than strictly blocking; the constraint-solving
  behavior it would have enabled is real via a different path now.

### Not started

`pata-fmt` line-width/wrap-point support. See the `Asili Feature release` project board for what
else is tracked.

## 0.5.0

`pata-cli` bumped; `asili-evaluator`/`pata-package` at patch bumps (internal-only fixes).

- **`pata ondoa <lib>`** landed as a command (fetch/hash primitives for `pata ongeza` landed as
  library code first, wired into the command itself in the Unreleased batch above).
- A round of real API-migration fixes for Dependabot bumps: `rand` 0.8→0.10 (`thread_rng()` →
  `rng()`, `Rng::gen()` → `RngExt::random()`), `pulldown-cmark` 0.9→0.13 (fixed the REPL's
  `?topic` markdown renderer), `sha2` 0.10→0.11 (digest type lost its `LowerHex` impl).
- Fixed `.github/dependabot.yml` — was still GitHub's unfilled default template; now targets
  `develop` explicitly for `cargo`/`npm`/`github-actions`.
- Fixed VS Code extension packaging (`vsce package` was silently producing a broken `.vsix` in
  this project's dev environment — npm 11's secret-redaction feature mangles UUID-shaped mount
  paths in the output `vsce` parses; fixed by having `esbuild` bundle the runtime dependency
  instead of relying on `vsce`'s own detection).
- `Makefile`'s `install-ext` now actually builds/packages/installs the extension, not just
  copies a binary. `extensions/vscode/node_modules/` untracked (564 files, committed since the
  repo's first commit, before it was gitignored).
- Two new project rules: no AI attribution in commits/PRs; keep the two GitHub Project boards in
  sync with real work.

Full entry: [CHANGELOG.md § 0.5.0](https://github.com/Asili-Programming/Asili/blob/main/CHANGELOG.md#050-pata-cli-asili-evaluator-pata-package-at-patch-bumps).

## 0.4.0

- **`Value` ↔ JSON codec**, **structured `EvalError`**, **`njia_na_kikomo`** (bounded channel),
  **`Kasha_GC` weak references** (`kasha_gc_dhaifu`/`.imarisha()`).
- **`mkondo_sikiliza`/`mkondo_tumikia`** — TCP listening socket + bounded worker-thread pool,
  extending the 1:1-OS-thread model rather than an async runtime.
- **TLS** — `tls_sanidi` + `mkondo_tumikia`'s optional `tls` parameter, via `rustls`.
- **HTTP/1.1 framing** — `mkondo_tumikia_http`, a separate entry point alongside the raw-bytes
  `mkondo_tumikia`, via `httparse`. New `Mkondo.soma_bailisi(kikomo)` bounded read — the
  keep-alive prerequisite `.soma()`'s read-to-EOF semantics couldn't support. (Chunked encoding,
  pipelining, and `Expect: 100-continue` were explicitly out of scope for 0.4.0 — all three
  shipped for real in the Unreleased batch above.)
- **`pata thibitisha`** gained trait-completeness and FFI-safety checks.
- **`pata nadhifu`** rewritten from naive string-replace to a real token-stream pretty-printer.

New `examples/mkondo_server/`, `examples/http_server/`. Full detail: [Networking and HTTP](Networking-and-HTTP), [CHANGELOG.md § 0.4.0](https://github.com/Asili-Programming/Asili/blob/main/CHANGELOG.md#040-coreevaluator-corelexer-coreparser-pata-cli-pata-fmt-pata-lsp).

## 0.3.0

- **`pata thibitisha --kiwango-cha-jaribio <0-100>`** — optional test-coverage-ratio gate (percent of `#[jaribio]` test functions relative to public `kazi`); not enforced unless passed.
- **`Faili`/`Mkondo`/`Kumbukumbu<T>` resource-handle types** — previously spec'd but entirely unimplemented. `faili_fungua`, `mkondo_unganisha`, `kumbukumbu_unda` return handles with `.soma()`/`.andika()`/`.funga()`/`.pata()`. Handles close their underlying OS resource automatically on scope exit via a real Rust `Drop` impl, not just on explicit `tupa`/`.funga()`.
- **Sifa (traits) now carry real method signatures and a completeness check** — previously nominal-only (a trait's body was discarded at parse time). Every `shughuli ya Target kwa Trait` / `shughuli ya Target: Trait` impl is now checked against the trait's required methods; a gap raises diagnostic `SEM105`. `Inasomeka`/`Inandikika` are now real built-in traits. No trait-object/dyn-dispatch — deliberately out of scope.
- **`Seti<T>` (set)** — full `HashSet`-backed implementation. Previously type-recognized only, with zero runtime backing.
- **`Namba_Kuu` (arbitrary-precision integer) / `Namba_Sahihi` (arbitrary-precision decimal)** — `num-bigint`/`bigdecimal`-backed. Constructed only via `namba_kuu_kutoka`/`namba_sahihi_kutoka` or casts (no literal syntax by design).
- **`Neno.herufi_kwa(i) -> Chaguo<Herufi>`** — character at a given grapheme position, closing a real gap where `.kata()`'s byte-range slicing could split a multi-byte character.
- **Concurrency: `tenda`/`njia`/`fungo`** (via `leta sambamba`) — replaces a previous non-functional stub under mismatched names (`anza_mwendo`/`subiri_mwendo`, matching nothing in the real API). 1:1 OS-thread model: `tenda(...)` spawns a real `std::thread`; `subiri_tenda(id)` reports only success/panic (`Tokeo<Tupu, Neno>`) — actual return values travel back via `njia` channels instead. `fungo(v)` wraps a value behind a mutex. `Kasha_GC<T>`/`Faili`/`Mkondo` are rejected from crossing the thread boundary, checked recursively.
- Decided the borrow-checker lifetime-inference strategy (region-based inference with named-region annotations for two structural-boundary cases) — a design decision, not yet an implementation.

### Fixed

- `shughuli ya Target kwa Trait { ... }` (the `kwa`-keyword trait-impl syntax) never actually dispatched its methods — `target`/`trait_name` were swapped in the parser for this syntax specifically. The `:`-colon syntax was always correct.
- `pata thibitisha`'s doc-coverage check was incorrectly flagging the newly-seeded `Inasomeka`/`Inandikika` traits as missing documentation.
- `mfumo::sikiliza_ishara`/`rejesha_ishara` had a return-type contract violation on non-Unix platforms (declared `Tupu`, actually returned `Tokeo`); both platforms now consistently return `Tokeo<Tupu, Neno>`.

Full entry with all technical detail: [CHANGELOG.md § 0.3.0](https://github.com/Asili-Programming/Asili/blob/main/CHANGELOG.md#030).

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

The language specification (`docs/spec/`) has its own changelog, tracking normative spec changes independently of implementation changes — the two often move together but aren't the same document.

Recent `Unreleased` spec entries mirror the implementation work above: the `#[kabla]`/`#[baada]`
system-attributes addition, `pata jaribu`'s `--muda`/`--chanjo` flags, `pata thibitisha`'s
type-stability check against a git tag, and the `/extensions/vscode` addition to the
project-structure table.

Earlier spec milestones, per `docs/spec/CHANGELOG.md`:

- **9.11 Concurrency** added to resolved decisions — the 1:1 OS-thread model, cross-thread value rules, `tenda`/`njia`/`fungo` contracts.
- **Standard library spec** filled in real signatures for `tenda`/`subiri_tenda`/`njia`/`fungo` and for `Faili`/`Mkondo`/`Kumbukumbu<T>` (previously prose-only or "defined at implementation").
- **Type system spec** updated for Sifa's real completeness check (`SEM105`) and the no-dyn-dispatch scope boundary; `Seti<T>` marked implemented; `Mfululizo` still blocked pending the borrow-checker lifetime decision.
- **1.1** — advanced control flow (`linganisha`, `vunja`, `endelea`, `lebo`), error propagation (`jaribu`, `?`), abstraction (Sifa, generics), memory/references, data shapes (`Chaguo<T>`, `Mfululizo`, `Jozi`, `Seti`), modules, concurrency primitives spec'd (async deferred), macros and system attributes.
- **1.0** — initial specification: philosophy, EDP, architecture, syntax, type system, standard library, tooling, execution pipeline, memory strategy, contribution workflow, resolved decisions 9.1–9.6.

## See also

- [Roadmap](Roadmap) — phase-by-phase implementation status (broader than just recent changes).
- [Production Readiness](Production-Readiness) — current known gaps.
- [Design Decisions](Design-Decisions) — the resolved-decisions doc in wiki form.
