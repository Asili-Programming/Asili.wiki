# Architecture

Asili follows a Linux-kernel-style modular layout: each top-level directory is a self-contained unit with a clear boundary, with subsystem maintainers per area (Kiini/Core, Dereva/Drivers, Pata/Tooling, Msingi/StdLib).

Normative source: [docs/spec/02-architecture-and-files.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/02-architecture-and-files.md)

## Workspace layout

The Cargo workspace root lists 13 members across three top-level directories:

```toml
[workspace]
members = [
  "core/diagnostics",
  "core/lexer",
  "core/parser",
  "core/evaluator",
  "pata/core",
  "pata/cli",
  "pata/fmt",
  "pata/package",
  "pata/runner",
  "pata/lsp",
  "pata/lint",
  "pata/dap",
  "driver/wasm",
]
```

| Directory | Swahili name | Role | Crate name(s) |
|---|---|---|---|
| `/core` | Kiini | Platform-agnostic lexer, parser, AST, evaluator, diagnostics (Mwalimu error reporting) | `asili-lexer`, `asili-parser`, `asili-evaluator`, `asili-diagnostics` |
| `/driver` | Mfumo / Dereva | Hardware/OS abstraction. **Dereva** is the internal HAL/FFI layer; **mfumo** is the high-level System API (StdLib) built on it | `asili-wasm` (only workspace member today) |
| `/pata` | Tooling | Shared resolver/formatter core, CLI, package manager, formatter (Nadhifu), linter, LSP (Mwalimu), debugger protocol (DAP) | `pata-core`, `pata-cli`, `pata-fmt`, `pata-package`, `pata-lsp`, `pata-lint`, `pata-dap`, `asili-runner` (bin `tenda`) |
| `/lib` | Maktaba | Standard library (Msingi) surface and tests, docs (`.asdoc`) — not a Cargo crate | n/a |
| `/target` | Pato | Generated binaries and intermediate `.asb` bytecode (Cargo's own build output dir, reused for the same purpose) | n/a |

The VS Code extension (Kiendelezi) and the browser playground live in their own repositories, [asili-vscode](https://github.com/Asili-Programming/asili-vscode) and [asili-playground](https://github.com/Asili-Programming/asili-playground), built against an Asili checkout.

Only `driver/wasm` is wired into the Cargo workspace today. The spec describes `driver/posix`, `driver/win32`, and `driver/embedded` as further HAL targets, but per the README's Layout table these are **stub placeholders, not yet in the Cargo workspace** — `driver/wasm` is the only implemented driver.

### `/core` (Kiini) breakdown

- **lexer/** (`asili-lexer`) — tokenizes Swahili input from `.as` and `.asi` files.
- **parser/** (`asili-parser`) — generates the AST; internally split into cursor (token stream), parse (statements/expressions), and semantic (types + analyzer, `core/parser/src/semantic/`). Integration tests live under `core/parser/tests/`.
- **evaluator/** (`asili-evaluator`) — tree-walking engine that processes the parsed `Module` (see the pipeline note below on what `.asb` actually contains). Integration tests live under `core/evaluator/tests/`.
- **diagnostics/** (`asili-diagnostics`) — the "Mwalimu" error-reporting system (context map / diagnostic codes like `SEM0xx`, `PAR0xx`, `RES0xx`).

### `/driver` (Mfumo) breakdown

- **wasm/** (`asili-wasm`) — the only implemented driver. Depends directly on `asili-lexer`, `asili-parser`, `asili-evaluator`; no separate bytecode/codegen step. See [Wasm Driver](Wasm-Driver) for the full dual-target design.
- **posix/**, **win32/**, **embedded/** — described in the spec as Linux/macOS syscalls, Windows syscalls, and bare-metal HAL (`.asm` generation) respectively, but not present as buildable crates today.

### `/pata` (Tooling) breakdown

- **core/** (`pata-core`) — the shared library both `pata-cli` and `pata-lsp` depend on: the disk-based module resolver (`resolve.rs`) and the `.asi` interface registry (`interface_registry.rs`). Extracted so `pata-cli`'s resolver/interface-registry work reaches the LSP too, instead of the LSP maintaining a second, smaller reimplementation.
- **cli/** (`pata-cli`) — command-line interface and REPL; owns the build pipeline (`pata jenga`), `pata.toml` parsing (including workspace `[eneo-kazi]` discovery), and drives `pata-core`/`pata-package`/`pata-fmt` (`pata nadhifu`)/`pata-lint` (`pata kagua`).
- **package/** (`pata-package`) — dependency resolution (real semver-range constraint solving, transitive registry-dependency walking with conflict detection), a local file-based registry index, real git/registry fetch with content-hashing, and `pata.lock` (real lockfile, re-verified against vendored content before every build).
- **fmt/** (`pata-fmt`, library only — run as `pata nadhifu`) — the "Nadhifu" formatter for `.as`/`.asi` files: a real token-stream/trivia-aware printer (re-tokenizes with `tokenize_with_trivia`, comment-preserving, never touches string/char literal contents) — not AST-based (no end-span on AST nodes yet), but not the old naive text-replace transform either. See [Formatting-and-Linting](Formatting-and-Linting).
- **lsp/** (`pata-lsp`) — the "Mwalimu" Language Server (tower-lsp-based), now built on `pata-core`'s shared resolver/formatter instead of its own parallel reimplementation.
- **lint/** (`pata-lint`, library only — run as `pata kagua`) — the linter (8 rules, `LINT001`-`LINT301`), configurable per-rule via `pata.toml`'s `[lint.rules]`.
- **dap/** (`pata-dap`, bin `pata-dap`) — Debug Adapter Protocol server. `DebugHook` (the trait it drives) is defined in `asili_evaluator::debug_hook`, not this crate — `core/` never depends on `pata/`, so the trait a `core/` type implements lives on the `core/` side, and `pata-dap` re-exports it. `RealDebugHook` is the genuine implementation native code's host calls at every statement of a debug build (breakpoints, stepping by call depth, pause, variable writes, stop for restart); `MockHook` (still in this crate) remains useful independently for exercising the DAP wire protocol without a real `.as` program on disk.
- **runner/** (`asili-runner`, binary name `tenda`) — a separate runner binary.

### `/lib` (Maktaba) breakdown

- **std/** — standard library surface written in `.as`/`.asi`. These are the in-language interface files for the same modules the evaluator's builtins implement natively (e.g. `hisabati`, `mfumo`) — the stdlib is both built-in (resolvable without disk I/O) and "written in the language."
- **tests/** — integration tests for the ecosystem.
- **docs/** — `.asdoc` templates consumed by `pata maelezo`.

## Execution pipeline

Per [docs/spec/07-execution-and-roadmap.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/07-execution-and-roadmap.md):

1. **Source** — `.as` and `.asi` (UTF-8).
2. **Lexer / Parser** — written in Rust (`asili-lexer` → `asili-parser`); produces an AST (`Module`).
3. **Semantic analysis / type checker** — strict-but-inferred (TypeScript-style), `core/parser/src/semantic/analyzer.rs`.
4. **Bytecode** — the pipeline nominally emits `.asb` for a VM.
5. **Execution** — a VM for terminal/web targets; **Pata Jenga** is specced to eventually produce native binaries via LLVM.

**What actually runs today (per [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md)): `.asb` is not real bytecode.** `core/evaluator/src/asb.rs` bincode-serializes the parsed AST `Module` as-is; running an `.asb` file re-interprets that AST via the tree-walk evaluator (`asili-evaluator`), the same engine that runs source directly. A separate, genuinely-started-but-incomplete bytecode VM exists (`core/evaluator/src/bytecode.rs`, `core/evaluator/src/tir.rs`, with a real TODO trail naming which opcodes are missing), but nothing in `pata jenga`'s default pipeline ever emits `format=bytecode` — it's disconnected from the path anyone actually uses. There is no LLVM backend; native-binary codegen is unbuilt (Phase IV).

Effectively, today's real pipeline is: **lex → parse → semantic analysis → (optionally serialize AST to `.asb`) → tree-walk evaluate**.

Attributes (`#[...]`) are resolved in the compiler pipeline after parse, before or during codegen. Conditional compilation (`#[sharti(...)]`) determines which code is included per target — implemented as a pipeline filter pass in `pata/cli/src/pipeline/` (see [sharti-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/sharti-design.md)); notably, `driver/wasm` does **not** run this filter (see [Wasm Driver](Wasm-Driver)).

## Memory strategy (execution-level)

- **Standard mode:** ownership and borrowing by default, deterministic drop of owned values and resources. Allocation failure → **Abort** (no `Tokeo` returned) unless a stricter allocator is configured.
- **Managed/GC modules (optional):** reference counting or tracing GC may be provided as opt-in library modules (e.g. `Kasha_GC<T>`), layered on top of the ownership model rather than replacing it. See [Data Shapes and Memory](Data-Shapes-and-Memory).
- **Embedded (planned):** static allocation, packed structs, `no_std` core library, no GC — not implemented; no embedded compilation target exists yet.

## File and artifact conventions

| Extension | Role | Owner |
|---|---|---|
| `.as` | Asili source (e.g. `main.as`, `hesabu.as`) | Author |
| `.asi` | Asili interface (headers / Sifa declarations) | Author |
| `pata.toml` | Project manifest (metadata, dependencies) | Author |
| `pata.lock` | Lockfile for deterministic builds | Tool |
| `.asb` | Asili bytecode (VM input) — in practice, a bincode-serialized AST `Module`, see above | Tool |
| `.asm` | Asili assembly (debug / `pata jenga --nguvu`) | Tool |
| `.asdoc` | Documentation templates for `pata maelezo` | Author / Tool |

## Development phases

| Phase | Name | Focus |
|---|---|---|
| I | Catalyst | Rust-based interpreter, terminal REPL, basic Pata — **done** |
| II | Synthesis | LSP (Mwalimu), Wasm support, managed/GC module (opt-in) — **done** |
| III | Resolution | Self-hosting (compiler written in Asili), borrow checker — **decided, not built** |
| IV | Nguvu | LLVM backend, embedded targets, manual memory, concurrency — **concurrency done; rest not started/stubbed** |

See [Roadmap](Roadmap) for the full phase-by-phase checklist.
