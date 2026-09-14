Normative source: [docs/spec/06-tooling-and-ecosystem.md](https://github.com/victorKariuki/Asili/blob/main/docs/spec/06-tooling-and-ecosystem.md) · command contracts: [pata/cli/commands/*.md](https://github.com/victorKariuki/Asili/tree/main/pata/cli/commands) · how-tos: [docs/howto/](https://github.com/victorKariuki/Asili/tree/main/docs/howto)

# CLI Reference

All commands are subcommands of the `pata` binary (`cargo run -p pata-cli -- <cmd>` when built from source, or `pata <cmd>` once installed on `PATH`). Every command supports `--msaada` for inline usage help.

## Command table

| Command | Purpose |
|---|---|
| [`pata jenga`](#pata-jenga) | Build project (or single file) to `.asb` bytecode |
| [`pata tenda`](#pata-tenda) | Run an already-built `.asb`/`.build.manifest` without rebuilding |
| [`pata jaribu`](#pata-jaribu) | Discover and run `#[jaribio]` tests |
| [`pata repl`](#pata-repl) | Interactive REPL |
| [`pata njozi`](#pata-njozi) | Scaffold a new project |
| [`pata ongeza`](#pata-ongeza) | Add a dependency to `pata.toml` |
| [`pata ondoa`](#pata-ondoa) | Remove a dependency from `pata.toml` |
| [`pata nadhifu`](#pata-nadhifu) | Format `.as`/`.asi` source |
| [`pata thibitisha`](#pata-thibitisha) | CI-style verification gate |
| [`pata mwalimu`](#pata-mwalimu) | Start the Mwalimu LSP server |

---

## `pata jenga`

Build project sources into bytecode, or execute the entrypoint directly.

```
matumizi: pata jenga [faili.as] [chagua...] [hoja za kuu...]
```

Flags (from the CLI's own usage string, `pata/cli/src/commands/jenga.rs`):

| Flag | Effect |
|---|---|
| `--tenda` | After building, run `kuu` with any trailing arguments |
| `--pato <njia>` | Output directory (default `kilele/`) |
| `--namna <dev\|release\|embedded>` | Build profile — **not yet implemented** (accepted but has no effect) |
| `--lengo <lengo>` | Build target (e.g. `native`, `wasm`); overrides `pata.toml`'s `[jenga] lengo`; default `native` |
| `--workspace-info` | Display workspace member information from `Asili.toml`'s `[workspace]` table and exit (no build) |
| `--msaada` | Show usage |

Without a file argument, builds the project rooted at the current directory's `pata.toml`, compiling from `[chanzo].kuingia`. With a `.as` file argument, compiles that single file standalone (no `pata.toml` required). Any non-flag word that isn't a recognized `.as` path is passed through to `kuu(hoja: Orodha<Neno>)`.

```bash
pata jenga                  # compile to kilele/<name>.asb
pata jenga --tenda          # compile and run kuu
pata jenga --tenda foo bar  # run kuu with hoja = ["foo", "bar"]
pata jenga script.as --tenda # compile+run a standalone file, no pata.toml
```

Emits `kilele/<name>.asb` plus a `<name>.build.manifest` sidecar file.

## `pata tenda`

Run an already-built artifact without recompiling.

```
matumizi: pata tenda <path.asb | path.build.manifest> [hoja za kuu...]
```

- `path.asb` — bytecode file; run directly.
- `path.build.manifest` — reads the `kilele=` line from the manifest, then runs that `.asb`.

```bash
pata tenda kilele/hello.asb
pata tenda kilele/hello.build.manifest foo bar
```

## `pata jaribu`

Discover and run `#[jaribio]`-tagged test functions.

Flags (`pata/cli/src/commands/jaribu.rs`):

| Flag | Effect |
|---|---|
| `--chuja <pattern>` | Run (or list) only tests whose name contains `pattern` |
| `--simama-haraka` | Stop on first failure |
| `--orodha` | List test names only (one per line); doesn't run them |
| `--nyuzi-za-jaribio <n>` | Run tests in parallel using `n` worker threads; default (omitted) runs sequentially |
| `--json` | Output structured JSON instead of text |

Exit codes: `0` all passed (or `--orodha` discovery succeeded), `1` one or more failed, `2` usage/config error.

```bash
pata jaribu
pata jaribu --orodha
pata jaribu --chuja jumla
pata jaribu --simama-haraka
```

Test functions take no arguments; use `paparika("msg")` to fail, or `rejesha` to pass:

```asili
#[jaribio]
kazi jaribu_jumla() -> Tupu {
  weka j = jumla(2, 3)
  ikiwa j != 5 { paparika("jumla inashindwa") }
  rejesha
}
```

Summary line: `jumla: N | sawa: M | kosa: K`, followed by `majaribio yote yamefaulu` or `majaribio K yameshindwa`.

## `pata repl`

Interactive REPL with a persistent environment.

```bash
pata repl
```

```
Asili REPL. Andika 'toka' au 'exit' kuondoka. ?mada = msaada (mf. ?hisabati). ?lugha en/sw = badilisha lugha ya msaada.
> weka x = 10
> weka y = 25
> x + y
Namba(35.0)
  (undani: 2)
```

- `toka` / `exit` — quit.
- `?mada` — inline help for a topic (e.g. `?hisabati`, `?orodha`); topic docs live under `docs/repl/en/` and `docs/repl/sw/`.
- `?lugha en` / `?lugha sw` — switch help language.

**Limitation:** most top-level items (`kazi`, `umbo`, `shughuli ya`, `jenum`, `sifa`, `leta`) cannot be typed at the prompt — every line is evaluated as a statement inside an implicit function body. `thabiti` is the one exception (behaves like `weka`). Write functions/structs/modules in a `.as` file and run with `pata jenga --tenda`.

## `pata njozi`

Scaffold a new project.

```
matumizi: pata njozi [chagua...] [jina_la_mradi] [njia]
```

Flags:

| Flag | Effect |
|---|---|
| `--kiasi` | Binary (application) template — default; generates project with `kuu(hoja: Orodha<Neno>)` entry point |
| `--maktaba` | Library template; generates project with `example()` function |

```bash
pata njozi                           # creates ./asili-app/ (binary template)
pata njozi mradi-wangu               # creates ./mradi-wangu/ (binary template)
pata njozi mradi-wangu /tmp/out      # creates project 'mradi-wangu' at /tmp/out (binary template)
pata njozi --maktaba maktaba-wangu   # creates ./maktaba-wangu/ (library template)
```

Creates `pata.toml`, `src/kuu.as`, `.gitignore`, `kilele/.gitkeep`, `.github/workflows/ci.yml`. Fails if the destination already exists and is non-empty.

## `pata ongeza`

Add a dependency entry to `pata.toml`.

```
matumizi: pata ongeza <lib> [--toleo <semver>]
```

```bash
pata ongeza jitu
# tegemezi 'jitu' imeongezwa
# imekamilika: tegemezi 'jitu' = '^0.1'

pata ongeza jitu --toleo "^1.0"
```

`--toleo` ("version") accepts a semver-like constraint string; default is `^0.1`. Writes/updates the `[tegemezi]` entry in `pata.toml` and regenerates `pata.lock` with a SHA-256 checksum.

**Does not fetch anything.** `pata_package::fetch_git`/`hash_dir` (real git-clone + content-hash) exist as library code (`pata/package/src/fetch.rs`), but `pata ongeza` itself doesn't call them yet — see [Package Management](Package-Management) for exactly what does and doesn't resolve, and [issue #17](https://github.com/victorKariuki/Asili/issues/17) for the tracked gap.

## `pata ondoa`

Remove a dependency entry from `pata.toml` and `pata.lock`.

```
matumizi: pata ondoa <jina-la-tegemezi>
```

```bash
pata ondoa jitu
# tegemezi 'jitu' imeondolewa
```

Removes the `[tegemezi]` entry and, if present, the matching `pata.lock` entry. No `--toleo`/other
flags — exact name match only. **Note:** this command currently has no dedicated tests of its own
(`cargo test -p pata-cli ondoa` finds none) — see
[issue #27](https://github.com/victorKariuki/Asili/issues/27).

## `pata nadhifu`

Format `.as`/`.asi` source files.

```bash
pata nadhifu              # format whole project in place
pata nadhifu src/kuu.as   # format one file
pata nadhifu src/         # format one directory
pata nadhifu --kagua      # check mode — no writes, exit 1 if unformatted
```

Only one path argument is accepted. Output on write mode: `imekamilika: mafaili N yalikaguliwa, M yamebadilishwa`. Check mode: `sawa: mafaili yote N yako katika muundo sahihi` (exit 0) or `format haijafuata viwango: mafaili N/M` (exit 1).

See [Formatting and Linting](Formatting-and-Linting) for the formatter's real limitations (it's a line-level text transform, not AST-based).

## `pata thibitisha`

CI-style verification gate — checks docs, trait completeness, FFI safety, formatting, and (opt-in) test coverage.

```bash
pata thibitisha
pata thibitisha --kiwango-cha-jaribio 80
```

On success: `thibitisha: sawa`, exit 0. On failure: exit 1, naming the first problem found.

`--kiwango-cha-jaribio <0-100>` — minimum percentage of `#[jaribio]` test functions relative to public `kazi`; not enforced unless passed.

See [Formatting and Linting](Formatting-and-Linting) for the full list of what it checks.

## `pata mwalimu`

Start the Mwalimu LSP server over stdio (blocking) — for editor integration, not interactive terminal use.

```bash
pata mwalimu
```

Equivalent standalone binary: `pata-lsp` (after `cargo build -p pata-lsp`). See [Editor Support](Editor-Support) for editor configuration and the full feature list.

---

## Global notes

- Every command's non-error output and messages are in Swahili (e.g. `imekamilika`, `imejengwa`, `sawa`).
- `pata jenga`'s single-file mode (passing a `.as` path directly) works without a `pata.toml` at all — useful for quick scripts.
- Command-level input/output/failure contracts are also tracked as design docs under [`pata/cli/commands/*.md`](https://github.com/victorKariuki/Asili/tree/main/pata/cli/commands) in the main repo, written before implementation for each command.
