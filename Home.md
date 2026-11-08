# Asili

**Asili** ("Origin / Nature") is a programming language that uses Swahili as its primary vocabulary for logic and structure — keywords like `kazi` (function), `weka` (let), `ikiwa` (if), `linganisha` (match), `rejesha` (return). The toolchain, **Pata**, is a single pipeline for learning, scripting, and embedded-style targets: a lexer/parser/semantic-analyzer/evaluator core, a CLI, an LSP server (Mwalimu), a formatter, a linter, and a package resolver.

- **Types:** primitives (`Namba`, `Neno`, `Ukweli`), collections (`Orodha<T>`, `Kamusi<K,V>`), `Chaguo<T>`, `Tokeo<T,E>`, structs and impls (`shughuli ya`).
- **Stdlib:** modular built-ins — msingi, mfumo, majira, matumizi, faili, hisabati, runtime, syscall, kiungo, sambamba — plus `lib/std` interface stubs.
- **Spec:** [docs/SPECIFICATION.md](https://github.com/Asili-Programming/Asili/blob/main/docs/SPECIFICATION.md) and [docs/spec/](https://github.com/Asili-Programming/Asili/tree/main/docs/spec) define the language and execution model.

Website (Swahili and English, with a browser playground): <https://asili-programming.github.io>

## Quick start

Prerequisite: a Rust toolchain (e.g. [rustup](https://rustup.rs/)).

```bash
# From the workspace root — builds the pata CLI and pata-lsp binary
cargo build

# Scaffold a new project (pata.toml + src/kuu.as)
cargo run -p pata-cli -- njozi mradi-wangu

cd mradi-wangu
cargo run -p pata-cli -- jenga          # compile to bytecode (.asb)
cargo run -p pata-cli -- jenga --tenda    # compile and run the entrypoint (kuu)
```

If `pata` is installed on your `PATH` (`make install` or `./sh/install.sh`), drop the `cargo run -p pata-cli --` prefix and just run `pata jenga --tenda`.

## Wiki Contents

### Getting Started
- [Getting Started](Getting-Started) — prerequisites, build, `pata njozi`, project layout, running and testing.
- [Examples](Examples) — every program under `examples/`, what each one demonstrates, and how to run it.

### Language Tour
- [Language Tour](Language-Tour) — orientation to the language docs and where each topic lives.
- [Language Basics](Language-Basics) — syntax, functions, variables, control flow.
- [Data Structures](Data-Structures) — `Orodha`, `Kamusi`, `Jozi`, structs, `Seti`, `Kasha_GC`.
- [Type System](Type-System) — primitives, generics, `Chaguo`/`Tokeo`, traits (`sifa`).
- [Error Handling](Error-Handling) — `Tokeo<T,E>`, `?` propagation, `jaribu`.

### Standard Library & Tooling
- [Standard Library](Standard-Library) — the msingi/mfumo/majira/matumizi/faili/hisabati/runtime/syscall/kiungo/sambamba modules.
- [Concurrency and Async](Concurrency-and-Async) — `sambamba`: `tenda`, `njia` (bounded/unbounded), `fungo`.
- [Networking and HTTP](Networking-and-HTTP) — `Mkondo` client/listener, bounded worker pool, TLS, HTTP/1.1 framing, JSON codec.
- [CLI Reference](CLI-Reference) — every `pata` subcommand.
- [Editor Support](Editor-Support) — the Mwalimu LSP server.
- [Formatting and Linting](Formatting-and-Linting) — `pata nadhifu`, `pata kagua` and `pata thibitisha`.
- [Package Management](Package-Management) — `pata.toml`, `pata ongeza`, path dependencies.

### Architecture & Internals
- [Architecture](Architecture) — workspace layout, compilation pipeline.
- [Macros](Macros) — attribute syntax (`#[jaribio]`, `#[sharti(...)]`).
- [Data Shapes and Memory](Data-Shapes-and-Memory) — value representation, `Kasha_GC<T>` design.
- [Wasm Driver](Wasm-Driver) — the browser/WASI target adapter.
- [Hardware and Data](Hardware-and-Data) — `wazi` unsafe/hardware access and the Takwimu/Akili (tensor, data, NLP) surface — design stage, not yet implemented.
- [Design Decisions](Design-Decisions) — resolved design questions and rationale.

### Project Status
- [Roadmap](Roadmap) — phase-by-phase implementation status.
- [Production Readiness](Production-Readiness) — gaps between current state and production use.

### Contributing & Community
- [Contributing](Contributing) — how to contribute.
- [Code of Conduct](Code-of-Conduct)
- [Security Policy](Security-Policy) — how to report vulnerabilities.
- [FAQ](FAQ)

### Release Notes
- [Changelog](Changelog) — version history.

## License

GNU General Public License v2.0 — see [LICENSE](https://github.com/Asili-Programming/Asili/blob/main/LICENSE).
