Normative source: [docs/howto/00-getting-started.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/00-getting-started.md)

## Prerequisites

- **Rust toolchain** — e.g. [rustup](https://rustup.rs). The compiler and tools are written in Rust.

## Build the toolchain

From the workspace root (the Asili repo root):

```bash
cargo build
```

This builds the `pata` CLI and the `pata-lsp` binary. The `pata` binary lands at `target/debug/pata` (or `target/release/pata` with `cargo build --release`).

## Create a new project

From an empty directory:

```bash
pata njozi
```

(Or, running from the repo without installing: `cargo run -p pata-cli -- njozi <jina_la_mradi> [njia]`. Both project name and destination path are optional positional arguments — `pata njozi` with no arguments scaffolds a project named `asili-app` in the current directory.)

This generates:

```
pata.toml
src/kuu.as
.gitignore
kilele/.gitkeep
```

`pata.toml`:

```toml
[jumla]
jina = "asili-app"
toleo = "0.1.0"
asili = "1.1"

[chanzo]
kuingia = "src/kuu.as"

[tegemezi]
```

`src/kuu.as` (the generated entrypoint):

```
leta matumizi

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    ikiwa hoja.urefu() > 1 {
        chapisha("Asili scaffold iko tayari.")
    } vinginevyo {
        chapisha("Habari Asili!")
    }
}
```

`kilele/` is the build output directory — `.gitignore` excludes everything under it except `.gitkeep`, plus `*.asb`/`*.asm` artifacts.

## Build and run

From an Asili project directory (one with `pata.toml` and `src/kuu.as`):

```bash
pata jenga            # compile the entrypoint to bytecode/artifacts
pata jenga --tenda    # compile AND execute the entrypoint
```

`pata jenga --tenda` accepts extra arguments after `--tenda`; they arrive in `kazi kuu(hoja: Orodha<Neno>)` as `hoja`.

To run an already-built artifact without recompiling:

```bash
pata tenda <path-to-.asb-or-.build.manifest>
```

## Run tests

From an Asili project directory:

```bash
pata jaribu             # discover and run every #[jaribio] function
pata jaribu --orodha    # list test names only, without running them
```

## Start the REPL

```bash
pata repl
```

Inside the REPL:

```
Asili REPL. Andika 'toka' au 'exit' kuondoka. ?mada = msaada (mf. ?hisabati). ?lugha en/sw = badilisha lugha ya msaada.
```

- `?mada` (e.g. `?hisabati`) shows a help topic, sourced from `docs/repl/{lang}/{topic}.md`.
- `?lugha en` / `?lugha sw` switches the help language between English and Swahili.
- `toka` or `exit` quits.

## Install `pata` on your PATH (optional)

Three options, from the repo root:

1. **Makefile:** `make install` (installs to `/usr/local/bin` by default), or `make install DESTDIR=~/.local/bin` for a user directory.
2. **Script:** `./sh/install.sh` builds and installs `pata` and `pata-lsp` into `~/.local/bin`, or pass a target directory: `./sh/install.sh /path/to/bin`.
3. **Manual:** `cargo build --release`, then copy `target/release/pata` and `target/release/pata-lsp` onto your `PATH`.

Once installed, drop the `cargo run -p pata-cli --` prefix used above and call `pata` directly (as shown in the command blocks).

## Where to go next

- [Examples](Examples) — runnable sample programs, from a phase-1 syntax tour to A* pathfinding.
- [Language Tour](Language-Tour) — the language docs under `docs/language/`.
- [CLI Reference](CLI-Reference) — the full `pata` subcommand table.
- Full Pata command reference: [docs/spec/06-tooling-and-ecosystem.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/06-tooling-and-ecosystem.md).
