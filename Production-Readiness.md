Normative source: [docs/design/pata-production-readiness.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/pata-production-readiness.md)

Scope: the `pata/` toolchain only (`core`, `cli`, `lsp`, `fmt`, `lint`, `package`, `runner`, `dap`). `core/` (lexer/parser/semantic analyzer/evaluator, the *language* implementation) is treated as a given — see [Roadmap](Roadmap) / `implementation-status.md` for that layer's gaps. Two tiers: a **floor** (what must be true before calling the toolchain production-ready) and a **stretch tier** (what would make it good, benchmarked against Cargo, Gleam, and Zig).

**Status headline: every floor item is done.** All five floor items below are complete, verified against real source and real tests, not just commit messages. Most of the stretch tier is done too — the remaining genuine gaps are: full salsa-style LSP incremental resolution (partial content-hash caching exists), `pata ongeza` being workspace-aware, and the AST-based formatter's struct-field/match-arm alignment (data-safety and `--diff` are both done; layout polish isn't).

## The floor — all done

| # | Item | Status |
|---|------|--------|
| 1 | `pata ongeza` must actually fetch + verify a dependency | **Done.** `pata ongeza --git` does a real `git2` clone + real SHA-256 content hash; a plain `pata ongeza <lib>` resolves against a real local file-based registry index, fetching and hashing on first use. `pata jenga` re-verifies every vendored dependency's content hash against `pata.lock` before every build — a tampered/swapped `.asili/packages/<name>/` directory is a hard build error. |
| 2 | CI pipeline | **Done** — `.github/workflows/ci.yml` runs `cargo build --workspace`, `cargo test --workspace`, lint, and `pata jenga` on every `examples/` project, on every push/PR. |
| 3 | Formatter must not corrupt source | **Done.** `pata-fmt` is a real token-stream/trivia-aware printer — re-tokenizes via `tokenize_with_trivia` (comments captured as trivia, not discarded), never touches string/char literal token contents. Verified idempotent across every file under `examples/`, byte-identical `pata jenga --tenda` output before/after formatting. |
| 4 | `pata thibitisha` must check what it claims to check | **Done — now checks 6 things, not the originally-documented 3.** Doc coverage, format compliance, project-wide trait completeness (every `sifa` reachable from the project has at least one impl — `SEM105` alone only catches an impl that already names a trait and gets it wrong), FFI-safety of `#[kiunganishi]` signatures, type-stability against the last `v<toleo>` git tag, and opt-in test-coverage ratio. As of this update, `thibitisha` also runs **every** check and reports all results (not just the first failure), with a `--json` mode for CI/editor integration. |
| 5 | Semantic-analyzer test coverage under the surface `pata` drives | **Done.** `pata-cli`'s own test suite now builds every real project under `examples/` and asserts zero diagnostics (`pipeline::compile::tests::every_example_project_builds_with_zero_diagnostics`) — a regression in the resolver/semantic-checker/formatter layer `pata` depends on is caught by `pata`'s own CI, not discovered by a user running `pata jenga` by hand. |

Relevant code for item 4: `pata/cli/src/commands/thibitisha.rs` (`enforce_trait_completeness`/`enforce_ffi_signatures`), `pata/cli/src/pipeline/stability.rs` (type-stability), `pata/cli/src/pipeline/interface_registry.rs` → moved to `pata-core` (`.asi` `sifa` parsing).

## Stretch tier

Ordered by leverage, not urgency. Benchmarked against Cargo, Gleam, and Zig.

| # | Item | Status |
|---|------|--------|
| 6 | Real package registry (Gleam/Hex-style) | **Done, both local and hosted.** `pata_package::LocalRegistry` is a real, working file-based index with real semver constraint solving and real transitive dependency resolution (a registry package's own declared deps are fetched and locked too, with real version-conflict detection across dependents). A `remote_registry` module adds a hosted-over-HTTP option: `fetch_index`/`fetch_and_verify` fetch a static-file index (Cargo alternative-registry RFC minimum surface) and verify a downloaded tarball's SHA-256 before extracting, wired into `Resolver::resolve` via a new `RegistrySource::Http` variant — confirmed via a real end-to-end resolver test, not just the module existing. |
| 7 | Wire up multi-package workspace support | **Done, and unified onto one manifest.** `pata.toml` itself gained an `[eneo-kazi]` table (`wanachama = [...]`) instead of requiring a separate `Asili.toml` file — one manifest file and one Swahili-keyed syntax for both leaf and workspace-root projects. `find_workspace_root` discovers a root by walking upward for a `pata.toml` with a non-empty `[eneo-kazi]`; `pata jenga --workspace-info` and `pata njozi --workspace` both use it. `pata ongeza` itself is still not workspace-aware (resolves against the single project's own `pata.toml`). See [Package Management](Package-Management). |
| 8 | LSP incremental re-resolution | **Partially done.** Two real, scoped fixes: `didChangeWatchedFiles` invalidates only the specific project root(s) whose files actually changed (not the entire cross-file resolution cache), and a `didChange` whose new text hashes identically to what's cached skips re-lex/re-parse/re-analyze entirely. What's still missing: finer-grained recomputation *within* one project root on a real content change — a cache miss still re-walks that project's whole import graph from its entrypoint, no per-file salsa-style recomputation yet. Inlay hints and code actions are real, functional LSP handlers (not the earlier structurally-inert placeholders this doc once flagged). |
| 9 | Lint rule depth | **Done for adversarial coverage; a new rule (`LINT301`, real unused-local-variable detection) shipped alongside it; per-rule configurability is done too.** 8 rules total (`LINT001`-`LINT301`), each configurable via `pata.toml`'s `[lint.rules]` table (severity, and per-rule options like `LINT101`'s line-count threshold), including disabling a rule entirely. |
| 10 | AST-based formatter (full pretty-printing) | Item 3's floor (don't corrupt data) is met. What's still open: a `pata.toml [fmt]`-configurable pretty-printer with struct-field/match-arm alignment beyond the current token-stream printer's layout rules, and `pata nadhifu --diff` — **`--diff` is now done** (unified-diff-style output via the `similar` crate), the alignment/config-surface work is the remaining piece. |

## Full build-out: what "complete," not MVP, looks like — current status

Two structural findings originally shaped the sequencing: `pata-lsp` couldn't depend on
`pata-cli` (binary-only, and the reverse dependency already existed), so a shared `pata-core`
crate needed extracting first; and the bytecode VM is a `core/evaluator` subsystem, out of this
doc's `pata/`-only scope.

| Order | Item | Status |
|---|---|---|
| 0 | Extract `pata-core` shared crate | **Done.** New `pata-core` crate holds the module resolver and `.asi` interface registry; `pata-lsp` depends on it directly, retiring its own parallel resolver reimplementation and copy-pasted formatter. |
| 1 | AST-based formatter rewrite | **Substantially done.** Real token-stream/trivia-aware printer (not the old text-replace transform), comment-preserving, `pata.toml [fmt]` config surface (line width/indent style/width), `--diff` mode. Full struct-field/match-arm alignment remains open (stretch item 10). |
| 2 | `pata ongeza` real fetch + content-hash verification | **Done.** Real git clone (`--git`) and real registry fetch, both content-hashed; `pata jenga` re-verifies the hash before every build. `pata ondoa` (remove) also done. |
| 3 | Real dependency resolver + registry backend | **Done.** Real semver-range constraint solving, a real local file-based registry index, and — as of this update — real transitive resolution with conflict detection. A *hosted* registry remains stretch-tier item 6's open gap. |
| 4 | Workspace wired into `pata jenga`/`pata ongeza` | **Done for `pata jenga`/`pata njozi`, unified onto `pata.toml`'s `[eneo-kazi]` (no separate `Asili.toml`); `pata ongeza` still not workspace-aware.** |
| 5 | `pata thibitisha` type-stability check | **Done.** Git-tag (`v<toleo>`) baseline diff, reachable via the check now running as part of every `thibitisha` invocation (not gated behind an unused flag). |
| 6 | `pata jaribu` full build-out | **Done.** Parallel execution (`--nyuzi-za-jaribio`), per-test timeout (`--muda`), `#[kabla]`/`#[baada]` setup/teardown fixtures, `--json` structured output, real line-level coverage instrumentation (`--chanjo`). |
| 7 | Mwalimu full build-out | **Partially done.** Inlay hints and code actions are real and functional. Full salsa-style incremental resolution remains open (stretch item 8). DAP (debugger) shipped as a separate crate (below), not as part of this item. |
| 8 | `pata-lint` rule depth (run as `pata kagua`) | **Done.** Adversarial fixture coverage, a new rule (`LINT301`), and per-rule configurability via `pata.toml`. |
| 9 | `pata njozi` template/scaffold improvements | **Done.** `--kiasi`/`--maktaba`/`--workspace` templates, generates `.github/workflows/ci.yml`. |

**DAP (Debug Adapter Protocol), added since the original plan — done.** A new `pata-dap`
crate implements the DAP protocol layer (`initialize`/`launch`/`setBreakpoints`/`continue`/
`stackTrace`/`scopes`/`variables`/etc.) against a `DebugHook` trait defined in
`asili_evaluator::debug_hook` (not in `pata-dap` itself — `core/` never depends on `pata/`, so
the trait a `core/` type implements lives on the `core/` side, and `pata-dap` re-exports it).
Real step-through debugging now exists: `RealDebugHook` is the genuine implementation the
interpreter's own statement-execution loop (`eval_stmt_impl`) calls into via `Runtime::
debug_hook`, pausing a running program at a configured breakpoint for real — not just the
protocol-testing `MockHook` (which remains useful independently for exercising the DAP wire
format without a real `.as` program on disk). Stepping (`next`/`stepIn`/`stepOut`, by call
depth), `pause`, `setVariable` (scalar locals), `evaluate` (visible names and literals) and
`restart` work too, with `stopped`/`exited`/`terminated` events; `attach` is refused, since only a
debug build launched by the debugger can be debugged. Open gaps: single-file `launch`, a
one-frame `stackTrace`, and the program's output sharing the DAP stdout stream.

`core/evaluator` bytecode-VM completion remains **externally blocked, not sequenced** — out of
this doc's `pata/`-only scope.

## Sources consulted

- [Testing and CI / production-readiness checklist practices](https://gentleduck.org/duck-registry-build/testing-ci)
- [Cargo Book: Dependency Resolution](https://doc.rust-lang.org/cargo/reference/resolver.html) and [Registry Index](https://doc.rust-lang.org/cargo/reference/registry-index.html)
- [Rust RFC 2141: Alternative Registries](https://rust-lang.github.io/rfcs/2141-alternative-registries.html)
- [Gleam usage — Hex.pm](https://hex.pm/docs/gleam-usage) and [gleam.toml docs](https://gleam.run/writing-gleam/gleam-toml/)
- [Zig and the M×N Supply Chain Problem (Andrew Nesbitt, 2026)](https://nesbitt.io/2026/01/29/zig-and-the-mxn-supply-chain-problem.html)
- [Kellnr — self-hosted Rust crate registry](https://blog.octabyte.io/posts/development/kellnr/kellnr-host-private-rust-crates-on-your-own-hardware-with-full-control/)
