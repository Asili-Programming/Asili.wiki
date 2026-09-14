Normative source: [docs/design/pata-production-readiness.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/pata-production-readiness.md)

Scope: the `pata/` toolchain only (`cli`, `lsp`, `fmt`, `lint`, `package`, `runner`). `core/` (lexer/parser/semantic analyzer/evaluator) is treated as a given — see [Roadmap](Roadmap) / `implementation-status.md` for that layer's gaps. Two tiers: a **floor** (what must be true before calling the toolchain production-ready) and a **stretch tier** (what would make it good, benchmarked against Cargo, Gleam, and Zig). Every floor item is tied to a specific, verified gap in the codebase, not a generic checklist.

The floor is deliberately narrow: gaps where the toolchain either lies about what it did (silent data loss, e.g. formatter corruption) or blocks the single most common toolchain operation (add a dependency, actually get its code). "No registry" is **not** disqualifying by itself — Zig shipped 1.0-track tooling for years on content-hash-pinned git/tarball URLs with no central registry, which is why floor item 1 below is scoped to "fetch and verify," not "stand up a registry server."

## The floor

| # | Item | Current state | Floor fix | Status |
|---|------|---------------|-----------|--------|
| 1 | `pata ongeza` must actually fetch + verify a dependency | Writes an entry to `pata.toml`/`pata.lock` but fetches nothing. `Resolver::resolve` does no I/O — `compute_checksum` hashes `sha256("{name}@{version}")` (the name string, not content). A version dependency only resolves at build time if source is *already* placed under `.asili/packages/<name>/src/<name>.as` by "some out-of-band means" (the code's own comment, `resolve.rs:80-83`). No HTTP client exists in `pata-package`'s `Cargo.toml`. Two different tarballs placed under the same path would produce identical checksums today. | `[tegemezi]` gains a `git`/`url` + optional `rev`/`tag` source (manifest already has unused `git`/`branch` fields on `DependencyTable`, `manifest.rs:69-71`). `pata ongeza` clones/fetches into `.asili/packages/<name>/`, computes a real SHA-256 over the fetched tree, writes it to `pata.lock`. `pata jenga` (or a new `pata sasisha`) verifies the vendored directory's hash against the lockfile before building. No registry index required. | Not done |
| 2 | CI pipeline | `.github/` contained only `PULL_REQUEST_TEMPLATE.md` and issue templates, no `workflows/`. ~180 passing tests, lint, and `pata jenga` on the example set only ran by hand. | One workflow on every push/PR to `main`/`develop`: `cargo build --workspace`, `cargo test --workspace`, `pata-lint` across `examples/`, `pata jenga` (build, not run) on every `examples/` project. | **Done** — `.github/workflows/ci.yml` |
| 3 | Formatter must not corrupt source | `canonical_format` (`pata/fmt/src/format.rs`) was a line-based text transform that could corrupt string literals containing `{`/`}`/`,`. Rewritten to a token-stream pretty-printer that never touches token contents — string/char literals survive by construction, comments are preserved instead of discarded, verified idempotent across every file under `examples/` plus byte-identical `pata jenga --tenda` output before/after on every example project. | Became token-aware, at minimum enough to never rewrite string/comment token contents. Full AST-based pretty-printing (item 10, stretch tier) remains open; this floor item is specifically about not corrupting data, which is fixed. | **Done** — see [Formatting and Linting](Formatting-and-Linting), [docs/design/nadhifu-formatter-design.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/nadhifu-formatter-design.md) |
| 4 | `pata thibitisha` must check what it claims to check | Originally implemented 3 of 6 documented checks (doc coverage, format compliance, opt-in test-coverage threshold). Missing: type-stability across versions, ABI compatibility for `kiungo`/FFI exports, trait-completeness. | Implement the missing checks or correctly scope/defer each. | **Done for 2 of 3** — see below |
| 5 | Semantic-analyzer test coverage under the surface `pata` drives | Not `core/`'s test coverage in general (out of this doc's scope) — specifically that `semantic_check_with_env_and_modules`, the actual cross-module entry point `pata-cli` calls, has zero direct test callers. Caused 3 of the 22 documented `implementation-status.md` bugs to ship silently (discarded type annotation, rejected destructuring pattern, unresolvable module constants). | `pata/cli` gains integration tests that build every example under `examples/` and assert zero diagnostics, so a regression is caught by pata's own CI (item 2), not by a user. | Not done |

### Item 4 detail — what shipped

- **Trait completeness**, implemented properly: `pata/cli`'s `.asi` interface-stub parser (`interface_registry.rs`) now extracts `sifa { ... }` blocks (previously untracked — only functions/constants were parsed from `.asi`), converts them to real `TraitDecl`s, threads them through `resolve.rs` into the merged module. `thibitisha` checks every trait reachable from the project has at least one impl anywhere — a check `SEM105` never covered (it only fires on an impl that names a trait and gets it wrong; a trait with **zero** impls compiled and shipped silently before this fix).
- **FFI-safety of `#[kiunganishi]` signatures**, implemented as the correctly scoped-down version: full ABI-compatibility checking needs a declared C signature to compare against, and none exists (`kiungo`/FFI is still a Phase IV stub). What's checkable today: every `#[kiunganishi]`-tagged function's parameter/return types must be primitives that could ever be ABI-safe (`Namba`/`Ukweli`/`Herufi`/`Tupu`/`Anuani`/fixed-width `Biti*`), rejecting `Orodha`/`Kamusi`/struct/other heap-owning types outright.
- **Type-stability across versions** remains unimplemented — correctly identified as blocked on a real prerequisite (a baseline snapshot of a prior published version), not deferred by choice. Decided approach: a git-tag (`v<toleo>`) baseline, once item 1's dependency-fetch path exists to make versioned publishing meaningful.

Relevant code: `pata/cli/src/commands/thibitisha.rs` (`enforce_trait_completeness`/`enforce_ffi_signatures`), `pata/cli/src/pipeline/interface_registry.rs` (`TraitStub`/`parse_asi_content`'s `sifa` handling), `docs/howto/04-validate-docs.md`.

## Stretch tier

Ordered by leverage, not urgency. Benchmarked against Cargo, Gleam, and Zig.

| # | Item | Detail |
|---|------|--------|
| 6 | Real package registry (Gleam/Hex-style) | Once item 1's git-source path is stable. `pata_package::Resolver::resolve` doesn't do constraint solving at all today — takes whatever version string is given and locks it verbatim (`_existing_lock` parameter unused, prefixed `_`). Reference: Gleam's `gleam.toml` + `manifest.toml` + Hex.pm split; Cargo's alternative-registry RFC (JSON index + tarball endpoint) as minimum API surface. |
| 7 | Wire up existing `Workspace`/multi-package support | `pata_package::Workspace::open` (`workspace.rs`, 173 lines) is fully implemented and unit-tested — `[workspace] members`, path validation, aggregated dependencies — but **zero CLI commands call it**. Pure wiring: `pata jenga`/`pata ongeza` need to open a workspace when `Asili.toml`'s `[workspace]` table exists (today only `pata.toml`, a different format, is read). |
| 8 | LSP incremental re-resolution | Mwalimu is the toolchain's most complete piece (diagnostics, hover, completion, goto-def, references, rename, workspace symbols) but every edit triggers a full workspace re-check — no incremental model. Reference: rust-analyzer's salsa-based incremental recomputation. |
| 9 | Lint rule depth | 7 rules across `naming.rs` (70 lines), `style.rs` (26 lines), `best_practices.rs` (120 lines). LINT201's over-counting bug already fixed this cycle; the rest haven't had equivalent scrutiny. |
| 10 | AST-based formatter (full pretty-printing) | Once item 3's floor is met: operator spacing, struct-field/match-arm alignment, configurable via `pata.toml`. Gleam's zero-config approach is the suggested default over rustfmt's many knobs. |

## Recommended order of work

1. **CI pipeline** (item 2) — cheapest, unblocks trusting every other fix stays fixed. **Done** (`.github/workflows/ci.yml`).
2. **`pata thibitisha` trait-completeness + FFI-safety checks** (item 4) — **done**, ahead of schedule once correctly scoped.
3. **Formatter data-safety fix** (item 3) — **done**, rewritten to a token-stream printer; see [Formatting and Linting](Formatting-and-Linting).
4. **`pata ongeza` real fetch + content-hash verification** over git/path sources (item 1) — highest-value remaining functional gap; also unblocks item 4's remaining type-stability check.
5. **`examples/`-driven integration tests in `pata-cli`'s own suite** (item 5) — needs item 2's CI to have teeth.
6. Stretch tier in the order listed above; registry (6) first since it continues item 4's groundwork.

Note: while items 1/3 were the only two `pata/`-scoped floor items open, a parallel, larger track landed outside this doc's scope — the `core/evaluator` HTTP/WASM production-readiness gaps (`Value`↔JSON codec, structured errors, the `Mkondo` listener/worker-pool, TLS, HTTP/1.1 framing). See [Networking and HTTP](Networking-and-HTTP) and [docs/design/http-server-design.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/http-server-design.md) — that track answers a different question ("can Asili serve as an HTTP backend") than this doc's ("is the `pata/` toolchain itself production-ready"), but is worth knowing about if you're evaluating overall production readiness rather than just the toolchain.

## Full build-out: dependency graph (beyond floor/stretch)

Two structural findings changed the sequencing versus a naive per-tool list:

- **`pata-lsp` cannot depend on `pata-cli`** — `pata-cli` is binary-only and already depends on `pata-lsp` (to launch `pata mwalimu`), so the reverse edge would cycle. `pata/lsp/src/workspace.rs` is a **second, independent reimplementation** of `pata-cli`'s module resolver (no version-dependency resolution, won't see the `.asi` trait-tracking added under item 4 unless duplicated). `pata/lsp/src/format.rs` is a literal copy-paste of `canonical_format` ("inlined ... to avoid circular dependencies"). Any "full" work on `pata-cli`'s resolver/formatter/interface registry silently does not reach the LSP without a shared crate first.
- **The bytecode VM is a `core/evaluator` subsystem**, out of this doc's `pata/`-only scope. `pata tenda` already dispatches to `run_bytecode` for bytecode-format `.asb` — the gap is entirely upstream (`bytecode.rs`'s ISA is an admitted skeleton, and nothing in `pata jenga` emits that format).

Sizing: **S** = days, single-crate; **M** = 1-2 weeks, 2-3 crates or a real design decision; **L** = multi-week, new subsystem, needs its own design doc.

| Order | Item | Size | Unblocks |
|---|---|---|---|
| 0 | Extract `pata-core` shared crate (module resolver + eventually the formatter out of `pata-cli`; `pata-lsp` depends on it directly, retiring the parallel resolver and copy-pasted formatter) | M | 1 (formatter reuse), 7/LSP (resolver + formatter reuse) |
| 1 | AST-based formatter rewrite (real pretty-printer visitor over the parsed `Module`; needs a zero-config-vs-`pata.toml [fmt]` decision; golden-file test suite; `--diff` mode) | L | thibitisha's format gate becomes trustworthy; LSP format-on-save inherits it |
| 2 | `pata ongeza` real fetch + content-hash verification (git-clone/tarball fetch into `.asili/packages/<name>/`; real SHA-256 over content; `pata ondoa` added alongside) | L | resolver, workspace wiring, type-stability check |
| 3 | Real dependency resolver (semver constraint solving, e.g. `^1.2`, `>=1.0, <2.0`) + registry backend (JSON index + tarball download, self-hostable, no API server required) | L | builds on 2; largest single item, needs its own design doc |
| 4 | `Workspace`/`Asili.toml` wired into `pata jenga`/`pata ongeza` | M | independent of 2/3 internally, valuable once 2 lands |
| 5 | `pata thibitisha` type-stability check (git-tag `v<toleo>` baseline: `git show <tag>:src/**/*.as` → parse → collect public signatures → diff — removed items, changed param/return/arity, changed trait signature) | M | builds on 2 |
| 6 | `pata jaribu` full build-out (parallel exec/worker-pool, per-test timeout, setup/teardown fixtures, JSON/JUnit output, coverage instrumentation, richer assertions beyond `paparika`) | M | independent |
| 7 | Mwalimu full build-out (salsa-style incremental resolution, inlay hints, code actions beyond the one existing doc-stub insertion, verified workspace-wide rename, DAP last within this item) | L | partially builds on 0 |
| 8 | `pata-lint` rule depth (adversarial fixture tests per rule, unused-variable/dead-code/shadowing/unreachable-code/redundant-match-arm rules, per-rule configurability, JSON output) | M | independent, lowest leverage |
| 9 | `pata njozi` template/scaffold improvements (library vs. binary templates, workspace scaffolding, generate a `ci.yml` stub) | S | benefits from 4 and the CI work already merged |

`core/evaluator` bytecode-VM completion is called out separately as **externally blocked, not sequenced** — revisiting the `pata/`-only scope boundary to include it is a decision for whoever picks this doc up next.

## Sources consulted

- [Testing and CI / production-readiness checklist practices](https://gentleduck.org/duck-registry-build/testing-ci)
- [Cargo Book: Dependency Resolution](https://doc.rust-lang.org/cargo/reference/resolver.html) and [Registry Index](https://doc.rust-lang.org/cargo/reference/registry-index.html)
- [Rust RFC 2141: Alternative Registries](https://rust-lang.github.io/rfcs/2141-alternative-registries.html)
- [Gleam usage — Hex.pm](https://hex.pm/docs/gleam-usage) and [gleam.toml docs](https://gleam.run/writing-gleam/gleam-toml/)
- [Zig and the M×N Supply Chain Problem (Andrew Nesbitt, 2026)](https://nesbitt.io/2026/01/29/zig-and-the-mxn-supply-chain-problem.html)
- [Kellnr — self-hosted Rust crate registry](https://blog.octabyte.io/posts/development/kellnr/kellnr-host-private-rust-crates-on-your-own-hardware-with-full-control/)
