Normative source: [docs/design/mwalimu-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/mwalimu-design.md) · [docs/howto/02-use-lsp.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/02-use-lsp.md) · [docs/howto/06-use-repl.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/06-use-repl.md)

# Editor Support

Asili's editor tooling is the **Mwalimu** ("teacher") LSP server, plus a VS Code extension that wraps it, plus REPL inline help for terminal-only workflows.

## Mwalimu (LSP) architecture

Implemented in the `pata/lsp` crate, built on `tower-lsp`. Transport is **stdio** (JSON-RPC over stdin/stdout) — the editor spawns the server process and talks to it; it is not meant to be run by hand in a terminal.

Module layout: `server.rs` (protocol glue), `diagnostics.rs`, `hover.rs`/`hover_format.rs`, `doc_store.rs` (in-memory URI → text map), `semantic.rs`, `symbols.rs` (document/workspace symbols, goto-definition, find-references, rename), `signature.rs`, `types.rs`, `format.rs`, `workspace.rs` (cross-file/workspace indexing).

On `didOpen`/`didChange`, the in-memory doc store updates and re-runs lex/parse/semantic/lint to republish diagnostics.

## What's implemented

Per `mwalimu-design.md`, which notes the LSP is "substantially more built than [the design doc] used to claim":

| Feature | Notes |
|---|---|
| Diagnostics | Lex, parse, semantic, and lint errors, published as you type, with Swahili error codes |
| Hover | Resolves identifiers to real semantic type information (variable/function/struct/trait signatures, generic type expansion) — not just a bare keyword lookup |
| Semantic tokens | Token-type classification (keyword, type, function, variable, parameter, property) for rich highlighting |
| Completion | Keywords, builtin types, builtin functions, module-level declarations (functions, structs, traits, constants) |
| Goto-definition | Jump to declaration of any function, struct, trait, enum, or constant |
| Find references | List all usages of a symbol |
| Document symbols | File outline (visible in VS Code's breadcrumb/Outline panel) |
| Workspace symbols | Search symbols by name prefix across open documents |
| Rename | Rename all occurrences of a symbol |
| Signature help | Parameter hints while typing a call |
| Document formatting | Format the active file (wraps `pata nadhifu`'s logic) |

**Debugging (DAP):** a separate server, `pata-dap` — launch a single `.as` file, line breakpoints, continue, step over/in/out, pause, variables, `setVariable` (scalar locals), `evaluate` (visible names and literals), restart; `attach` is refused. Not yet: conditional breakpoints, a multi-frame call stack, routing the program's output into `output` events (it currently shares the DAP stdout stream). See `docs/design/dap-later.md`.

## Running it

```bash
pata mwalimu       # via the CLI, runs pata_lsp::run_stdio_blocking() in-process
pata-lsp            # standalone binary, same behavior (cargo build -p pata-lsp)
```

Editor configuration — point your LSP client at either:

| Command | Arguments |
|---|---|
| `pata` | `["mwalimu"]` |
| `pata-lsp` | (none) |

Generic `settings.json`-style config (matches the VS Code extension's own settings keys —
see below):

```json
{
  "asili.serverPath": "pata",
  "asili.serverArgs": ["mwalimu"]
}
```

## VS Code extension

Source: its own repository, [asili-vscode](https://github.com/Asili-Programming/asili-vscode). Package id `asili`, publisher `asili`, version `0.2.0` at time of writing.

### Setup

The bundled language server is built from an Asili checkout (by default a sibling clone,
`../Asili`; `ASILI_DIR` names another):

- **Build:** `npm install`, `npm run build-lsp` (builds `pata-lsp` into `bin/`), `npm run compile`
  (esbuild inlines `vscode-languageclient` and its own dependencies into a single
  `out/extension.js`, so no `node_modules` need to ship in the `.vsix`).
- **Development:** open the repository in VS Code and press **F5** (Run Extension) to launch an
  Extension Development Host without packaging anything.
- **Packaging:** `npx @vscode/vsce package --no-dependencies` (produces `asili-<version>.vsix`),
  then `code --install-extension asili-<version>.vsix`. `--no-dependencies` is correct here, not
  a workaround — esbuild already inlined everything the extension needs at runtime, so there's
  nothing left for `vsce` to detect and copy.

The extension starts `pata mwalimu` as the language server — make sure `pata` is on `PATH`, or configure:

```json
{
  "asili.serverPath": "/path/to/pata-cli",
  "asili.serverArgs": ["mwalimu"],
  "asili.cliPath": "/path/to/pata"
}
```

`asili.cliPath` is separate from `asili.serverPath` because the "Run Test" code lens shells out to the `pata` CLI directly (separate process from the language server, which may be a bundled `pata-lsp` binary with no sibling `pata`).

Build `pata` from source if needed: `cargo build -p pata-cli`.

### Features (from the extension's own README/package.json)

**Highlighting**
- Grammar-based syntax highlighting for `.as`/`.asi` (keywords, strings, numbers, comments, attributes, operators) plus `pata.toml`/`pata.lock` manifest syntax highlighting.
- Semantic highlighting layered on top (needs the LSP running) — every *usage* of a variable/parameter/function is colored, not just declarations; covers module-level constants, struct-literal field names, match-arm pattern bindings, and enum variants (`Some`/`Ok`/`Err`/custom get a dedicated token type). `thabiti` bindings render differently from `weka`; builtins render differently from user functions.

**Editing**
- Hover, signature help (with real parameter names, including cross-file calls into your own project files).
- Completion: keywords, builtin types/functions, module-level declarations.
- Code actions: quick-fix "Add doc comment" for missing-doc diagnostics.
- Code lens: a "▶ Run Test" lens above every `#[jaribio]` function, running `pata jaribu --filter <name>` in an integrated terminal (note: the underlying CLI flag is `--chuja`, not `--filter` — `--filter` is the extension README's English gloss).
- Formatting, folding ranges, rename (with `prepareRename` validation), document highlight ("highlight occurrences").

**Navigation** — goto-definition, find references, document symbols, workspace symbol search, all **across files** in the project (not just the open buffer): calls into sibling `.as` files resolve, and symbol search finds declarations in unopened files.

**Diagnostics** — lex/parse/semantic/lint errors as you type; cross-file aware (resolves `pata.toml` and `leta`-imported files, so legitimate calls into your own other project files aren't false-positived as undefined); re-checked automatically when a `.as`/`pata.toml`/`pata.lock` file changes on disk, including edits made outside the editor.

Cross-file features need a `pata.toml` at the workspace root — without one, single-file features still work.

Registered command: `asili.runTest` ("Asili: Run Test").

## REPL inline help

```bash
pata repl
```

`?mada` shows help for a topic (e.g. `?hisabati`, `?orodha`) — sourced from `docs/repl/en/` (English) or `docs/repl/sw/` (Swahili). Switch languages inside the REPL with `?lugha en` / `?lugha sw`. See [CLI Reference](CLI-Reference#pata-repl) for full REPL usage and its one real limitation (most top-level declarations can't be typed at the prompt).
