# Contributing

Normative source: [CONTRIBUTING.md](https://github.com/victorKariuki/Asili/blob/main/CONTRIBUTING.md)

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

- **`core/`** — the language core: lexer, parser, semantic analyzer, evaluator.
  - Add or extend built-in functions under `core/evaluator/src/builtins/`.
  - Stdlib export contracts (which names a module exposes, and their type signatures) live in `pata/cli/src/pipeline/builtin_modules.rs` — keep this in sync with anything you add to `core/evaluator/src/builtins/`.
- **`pata/`** — the CLI (`pata-cli`), runner, and LSP.
  - Entrypoint: `pata/cli/src/main.rs`.
  - Commands live in `commands/`; the build/resolve/run pipeline lives in `pipeline/`.
- **`lib/std/`** — `.asi` interface stubs for the standard library. Keep these in sync with the actual built-in modules and with `builtin_modules.rs` — the stub, the export table, and the implementation are three places describing the same contract.
- **`docs/spec/`** — the formal language specification. Any spec change should be reflected in [docs/spec/CHANGELOG.md](https://github.com/victorKariuki/Asili/blob/main/docs/spec/CHANGELOG.md).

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

- Language and execution semantics are normatively defined in [docs/SPECIFICATION.md](https://github.com/victorKariuki/Asili/blob/main/docs/SPECIFICATION.md) and the [docs/spec/](https://github.com/victorKariuki/Asili/tree/main/docs/spec) directory. Discuss proposed language/spec changes in an issue or PR before large edits — this is normative material, not implementation detail.
- Design notes and rationale (non-normative) live under [docs/design/](https://github.com/victorKariuki/Asili/tree/main/docs/design). Significant tooling or architecture changes may warrant a new or updated doc there, and/or an entry in the spec changelog.

## Questions

Open an issue for questions about the contribution workflow, architecture, or the specification itself.

## See also

- [Getting Started](Getting-Started) — the wiki's own walkthrough of build/run/test for users (not just contributors).
- [Architecture](Architecture) — workspace layout and compilation pipeline in more depth.
- [Design Decisions](Design-Decisions) — resolved design questions and their rationale.
