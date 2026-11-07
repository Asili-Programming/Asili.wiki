# Contributing

Normative source: [CONTRIBUTING.md](https://github.com/Asili-Programming/Asili/blob/main/CONTRIBUTING.md)

Contributions are welcome. This page adapts the repository's `CONTRIBUTING.md` for the wiki; if the two ever disagree, the file in the repo wins.

## Development setup

1. Clone the repository and open the workspace root.
2. Install a Rust toolchain (e.g. [rustup](https://rustup.rs/)).
3. Build: `cargo build`
4. Run tests: `cargo test`

The evaluator's integration suite includes a recursion-depth stress test. If you need to skip it (e.g. on a slow machine or debug build):

```bash
cargo test -p asili-evaluator --test integration -- --skip recursion_depth
```

## Project structure — where to make changes

- **`core/`** — the language core: `diagnostics` (shared error/diagnostic types), `lexer`, `parser` (includes the semantic analyzer), `evaluator` (interpreter + bytecode VM + built-ins).
  - Add or extend built-in functions under `core/evaluator/src/builtins/`.
  - `core/` never depends on `pata/` — a type `core/` needs to expose to `pata/` (e.g. the `DebugHook` trait `pata-dap` drives) is defined on the `core/` side and re-exported, not the other way around.
- **`pata/`** — the toolchain, one crate per concern: `cli` (the `pata` binary), `core` (shared module resolver used by both `cli` and `lsp`), `fmt` (`pata nadhifu`), `lint` (`pata-lint`), `package` (dependency resolution/lockfile/registry), `runner` (`.asb` execution, bin `tenda`), `lsp` (Mwalimu), `dap` (Debug Adapter Protocol server).
  - `pata-cli`'s entrypoint: `pata/cli/src/main.rs`; commands live in `commands/`, the build/resolve/run pipeline in `pipeline/`.
- **`extensions/vscode/`** — the VS Code extension. `src/extension.ts` is the entry point; bundled with `esbuild` rather than shipping `node_modules` in the packaged `.vsix`. `make install-ext` from the repo root builds, packages, and installs it in one step.
- **`lib/std/`** — `.asi` interface stubs for the standard library. Keep these in sync with the actual built-in modules — the stub and the implementation are two places describing the same contract.
- **`docs/spec/`** — the formal language specification. Any spec change should be reflected in [docs/spec/CHANGELOG.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/CHANGELOG.md).

## API documentation

Generated API reference (for reading the code — see [Editor Support](Editor-Support) and the
rest of this wiki for how to *use* Asili/Pata) is published at
<https://asili-programming.github.io/Asili/>, rebuilt automatically on every push to `main`.

To build it locally:

- **Rust (rustdoc):** `cargo doc --workspace --no-deps --open`. CI runs this with
  `RUSTDOCFLAGS=-D warnings`, so a broken intra-doc link or unescaped `<T>`/`[...]` in a doc
  comment fails the build — wrap generic syntax like `` `Kasha_GC<T>` `` in backticks, escape
  `#[attr]`/`<placeholder>` text the same way.
- **VS Code extension (TypeDoc):** `cd extensions/vscode/docs-tooling && npm install && npm run
  typedoc`. TypeDoc lives in its own `docs-tooling/` package with its own pinned
  `typescript@^5.9`, separate from the extension's real `typescript@^7.0` devDependency —
  TypeDoc's peer-dependency range doesn't support the newer compiler yet.

## Code and style

- **Rust code:** format with `cargo fmt`; follow the existing patterns already used in each crate (error handling conventions, naming) rather than introducing a new style locally.
- **Asili source** (examples, test fixtures, etc.): use Swahili keywords and match the style already shown in `examples/` and `docs/spec/`.
- **Imports:** keep imports at the top of files; avoid inline imports.

## Testing

| Scope | Command |
|-------|---------|
| Everything | `cargo test` |
| Evaluator integration suite | `cargo test -p asili-evaluator --test integration` |
| CLI | `cargo test -p pata-cli` |
| Example project sanity check | From an example directory (e.g. `examples/asi_sample`): `cargo run -p pata-cli -- jenga --tenda` |

New behavior should come with tests where practical — parser, semantic, evaluator, or CLI tests, whichever layer the change actually lives in.

## Submitting changes

Asili uses [Git-Flow](https://github.com/nvie/gitflow) for branching.

1. **Branch:**
   - Feature: `git flow feature start <name>`
   - Bugfix: `git flow bugfix start <name>`
2. **Develop and commit** with clear, concise commit messages.
3. **Finish** the branch with Git-Flow:
   - Feature: `git flow feature finish <name>`
   - Bugfix: `git flow bugfix finish <name>`
4. **Push** your changes to the remote.
5. **Open a pull request** against `main` (typically reserved for releases) or `develop`, following normal Git-Flow practice.
6. **Describe** what changed and why in the PR; reference related issues or spec sections where relevant.
7. Make sure **CI** (if configured for the target branch) and a local `cargo test` both pass before requesting review.

## Specification and design changes

- Language and execution semantics are normatively defined in [docs/SPECIFICATION.md](https://github.com/Asili-Programming/Asili/blob/main/docs/SPECIFICATION.md) and the [docs/spec/](https://github.com/Asili-Programming/Asili/tree/main/docs/spec) directory. Discuss proposed language/spec changes in an issue or PR before large edits — this is normative material, not implementation detail.
- Design notes and rationale (non-normative) live under [docs/design/](https://github.com/Asili-Programming/Asili/tree/main/docs/design). Significant tooling or architecture changes may warrant a new or updated doc there, and/or an entry in the spec changelog.

## Questions

Open an issue for questions about the contribution workflow, architecture, or the specification itself.

## See also

- [Getting Started](Getting-Started) — the wiki's own walkthrough of build/run/test for users (not just contributors).
- [Architecture](Architecture) — workspace layout and compilation pipeline in more depth.
- [Design Decisions](Design-Decisions) — resolved design questions and their rationale.
