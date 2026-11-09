# Architecture

Asili follows a Linux-kernel-style modular layout: each top-level directory is a self-contained unit with a clear boundary, with subsystem maintainers per area (Kiini/Core, Dereva/Drivers, Pata/Tooling, Msingi/StdLib).

Normative source: [docs/spec/02-architecture-and-files.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/02-architecture-and-files.md)

## Workspace layout

The Cargo workspace root lists 18 members across `core/`, `pata/`, and `driver/`:

```toml
[workspace]
members = [
  "core/diagnostics", "core/lexer", "core/parser", "core/trace",
  "core/evaluator", "core/mtandao",
  "pata/core", "pata/package", "pata/config", "pata/cli", "pata/fmt",
  "pata/lsp", "pata/lint", "pata/runner", "pata/runner/mem", "pata/dap",
  "driver/wasm", "driver/kifaa",
]
```

| Directory | Swahili name | Role | Crate name(s) |
|---|---|---|---|
| `/core` | Kiini | Platform-agnostic lexer, parser, AST, evaluator, diagnostics (Mwalimu error reporting) | `asili-lexer`, `asili-parser`, `asili-evaluator`, `asili-diagnostics`, `asili-mtandao`, `asili-trace` |
| `/driver` | Mfumo / Dereva | Hardware/OS abstraction and device runtime | `asili-wasm`, `asili-kifaa` |
| `/pata` | Tooling | Shared resolver/formatter core, CLI, package manager, formatter (Nadhifu), linter, LSP (Mwalimu), debugger protocol (DAP) | `pata-core`, `pata-config`, `pata-cli`, `pata-fmt`, `pata-package`, `pata-lsp`, `pata-lint`, `pata-dap`, `asili-runner` (bin `tenda`), `asili-mem` |
| `/lib` | Maktaba | Standard library (Msingi) surface and tests, docs (`.asdoc`) — not a Cargo crate | n/a |
| `/target` | Pato | Generated binaries and intermediate `.asb` bytecode (Cargo's own build output dir, reused for the same purpose) | n/a |

The VS Code extension (Kiendelezi) and the browser playground live in their own repositories, [asili-vscode](https://github.com/Asili-Programming/asili-vscode) and [asili-playground](https://github.com/Asili-Programming/asili-playground), built against an Asili checkout.

`driver/wasm` and `driver/kifaa` are Cargo workspace members. The ESP32 device code generator is part of `core/evaluator`; it emits objects that ESP-IDF links directly.

### `/core` (Kiini) breakdown

- **lexer/** (`asili-lexer`) — tokenizes Swahili input from `.as` and `.asi` files.
- **parser/** (`asili-parser`) — generates the AST; internally split into cursor (token stream), parse (statements/expressions), and semantic (types + analyzer, `core/parser/src/semantic/`). Integration tests live under `core/parser/tests/`.
- **evaluator/** (`asili-evaluator`) — lowers programs to bytecode and runs them as native code through `nguvu`: x86-64/AArch64, strict-function device objects for Cortex-M/ESP32, or wasm modules in the browser. There is no interpreter or fallback; unsupported lowering is a build error. Integration tests live under `core/evaluator/tests/`.
- **diagnostics/** (`asili-diagnostics`) — the "Mwalimu" error-reporting system (context map / diagnostic codes like `SEM0xx`, `PAR0xx`, `RES0xx`).

### `/driver` (Mfumo) breakdown

- **wasm/** (`asili-wasm`) — browser/WASI driver. See [Wasm Driver](Wasm-Driver) for the dual-target design.
- **kifaa/** (`asili-kifaa`) — `no_std` Cortex-M device runtime. ESP32 object code is emitted by `nguvu` and needs no Asili runtime library.
- **posix/**, **win32/**, **embedded/** — documented platform/HAL areas, not separate workspace crates.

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

The execution path is **source → lex/parse → semantic analysis → typed bytecode → `nguvu`**.
`pata jenga` emits a native image for x86-64/AArch64, strict-function ELF objects for Cortex-M
or ESP32, and wasm for the browser target. The runner compiles native code in memory if a
compatible image is absent; there is no interpreter or fallback, and a construct that cannot be
lowered fails the build. Native host operations share the language's semantics in
`eval/ops.rs`, `eval/methods.rs` and `eval/pattern.rs`.

Attributes (`#[...]`) are resolved in the compiler pipeline after parse, before or during codegen. Conditional compilation (`#[sharti(...)]`) determines which code is included per target — implemented as a pipeline filter pass in `pata/cli/src/pipeline/` (see [sharti-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/sharti-design.md)); notably, `driver/wasm` does **not** run this filter (see [Wasm Driver](Wasm-Driver)).

## Memory strategy (execution-level)

- **Standard mode:** ownership and borrowing by default, deterministic drop of owned values and resources. Allocation failure → **Abort** (no `Tokeo` returned) unless a stricter allocator is configured.
- **Managed/GC modules (optional):** reference counting or tracing GC may be provided as opt-in library modules (e.g. `Kasha_GC<T>`), layered on top of the ownership model rather than replacing it. See [Data Shapes and Memory](Data-Shapes-and-Memory).
- **Embedded targets:** strict functions compile for Cortex-M and ESP32. Cortex-M uses the
  `no_std` runtime in `driver/kifaa`; ESP32 firmware links the emitted object directly and does
  not need an Asili runtime library. This does not imply the designed pointer/allocator APIs are
  implemented.

## File and artifact conventions

| Extension | Role | Owner |
|---|---|---|
| `.as` | Asili source (e.g. `main.as`, `hesabu.as`) | Author |
| `.asi` | Asili interface (headers / Sifa declarations) | Author |
| `pata.toml` | Project manifest (metadata, dependencies) | Author |
| `pata.lock` | Lockfile for deterministic builds | Tool |
| `.asb` | Asili bytecode (native backend input) | Tool |
| `.asm` | Asili assembly (debug / `pata jenga --nguvu`) | Tool |
| `.asdoc` | Documentation templates for `pata maelezo` | Author / Tool |

## Development phases

| Phase | Name | Focus |
|---|---|---|
| I | Catalyst | Rust-based lexer, parser, semantic analysis, terminal REPL, basic Pata — **done** |
| II | Synthesis | LSP (Mwalimu), Wasm support, managed/GC module (opt-in) — **done** |
| III | Resolution | Self-hosting (compiler written in Asili), borrow checker — **decided, not built** |
| IV | Nguvu | Native backend and Cortex-M/ESP32 device targets; concurrency and device codegen implemented, FFI/manual memory remain incomplete or stubbed |

See [Roadmap](Roadmap) for the full phase-by-phase checklist.
