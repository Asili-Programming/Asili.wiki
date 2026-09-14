Normative source: [docs/design/package-manager-design.md](https://github.com/victorKariuki/Asili/blob/main/docs/design/package-manager-design.md) · [docs/spec/06-tooling-and-ecosystem.md](https://github.com/victorKariuki/Asili/blob/main/docs/spec/06-tooling-and-ecosystem.md) · [docs/howto/05-add-dependency.md](https://github.com/victorKariuki/Asili/blob/main/docs/howto/05-add-dependency.md)

# Package Management

**Status headline: `pata ongeza` still doesn't fetch anything, but the primitives it needs now exist.** Only **path dependencies** and **locally-vendored version dependencies** actually resolve through `pata ongeza`/`pata jenga`. `pata_package::Resolver::resolve` still does no I/O beyond building a lockfile object in memory, and `pata ongeza`'s own source comment (`pata/cli/src/commands/ongeza.rs`) still says: *"writes the dependency to pata.toml and generates pata.lock, but does NOT actually download or resolve the package."* What's changed: `pata_package::fetch_git`/`hash_dir` (real git-clone + real SHA-256 content hash, `pata/package/src/fetch.rs`) now exist as library code — confirmed real and tested — but nothing in `pata/cli` calls them yet. See [issue #17](https://github.com/victorKariuki/Asili/issues/17).

## Architecture: two formats, one adapter

There are, confusingly, **two manifest formats** in this codebase:

1. **`pata.toml`** — the real, on-disk format every Asili project actually uses. Swahili section/key names (`[jumla]`/`jina`/`toleo`/`asili`, `[chanzo]`/`kuingia`, `[tegemezi]`, `[jenga]`/`lengo`). Parsed by a hand-rolled line scanner (`load_project_config` in `pata/cli/src/pipeline/project.rs`) — not TOML-crate parsing, not serde.
2. **`Asili.toml`** — the format the `pata-package` library crate itself defines (English keys, serde-derived: `[package]`/`[dependencies]`/`[workspace]`). **Nothing in `pata/cli` reads or writes `Asili.toml`** — it exists only as a library-internal type, exercised by the crate's own unit tests.

The CLI bridges the two with an in-memory adapter: `pata.toml`'s parsed `Dependency` enum (`Version(String)` / `Path(PathBuf)`) is converted to `pata_package::manifest::Dependency` only at the point resolution/locking actually happens, then converted back when reading `pata.lock`. The two formats were deliberately **not unified** — migrating `pata.toml` to `Asili.toml` would be a breaking change to every existing project file, and the Swahili keyword surface is part of the language's documented identity.

**Update:** `pata_package::Workspace` is no longer entirely unused — `pata jenga` now calls `find_workspace_root` (`pata/cli/src/pipeline/project.rs`), which opens a `Workspace` when `Asili.toml`'s `[workspace]` table exists (confirmed via `grep`, not just the commit that added it — see `pata jenga --workspace-info`). `pata ongeza` is still not workspace-aware.

## `pata.toml` structure

```toml
[jumla]
jina = "sambamba"
toleo = "0.1.0"
asili = "1.1"

[chanzo]
kuingia = "src/kuu.as"

[tegemezi]
# jitu = "^0.1"
```

| Section | Keys | Meaning |
|---|---|---|
| `[jumla]` | `jina`, `toleo`, `asili` | Project name, version, and target language version |
| `[chanzo]` | `kuingia` | Entrypoint source file (e.g. `src/kuu.as`) |
| `[tegemezi]` | `<name> = "<constraint>"` | Dependencies — semver-like version string, or a path-dependency table |
| `[jenga]` (optional) | `lengo` | Default build target (`native`/`wasm`), overridable with `pata jenga --lengo` |

`pata njozi` scaffolds exactly this shape.

## Adding a dependency: `pata ongeza`

```bash
pata ongeza jitu
# tegemezi 'jitu' imeongezwa
# imekamilika: tegemezi 'jitu' = '^0.1'

pata ongeza jitu --toleo "^1.0"
```

`--toleo` accepts a semver-like constraint; default `^0.1`. This writes/updates the `[tegemezi]` entry in `pata.toml` and regenerates `pata.lock`. **It does not fetch, download, or resolve the package from anywhere** — it's for recording a dependency you're providing another way.

**Update:** real fetch/hash primitives now exist as library code — `pata_package::fetch_git`/
`hash_dir` (`pata/package/src/fetch.rs`), a real `git2`-based clone plus a real SHA-256 content
hash over the fetched tree. `pata ongeza` itself does not call them yet (confirmed via `grep`) —
the building blocks exist, the command that should use them doesn't. Tracked as
[issue #17](https://github.com/victorKariuki/Asili/issues/17).

## Removing a dependency: `pata ondoa`

```bash
pata ondoa jitu
# tegemezi 'jitu' imeondolewa
```

Removes the `[tegemezi]` entry from `pata.toml` and the matching entry from `pata.lock`, if
present. New this cycle — the missing counterpart to `pata ongeza`. No dedicated tests yet
([issue #27](https://github.com/victorKariuki/Asili/issues/27)).

## What actually resolves

### Path dependencies

```toml
[tegemezi]
jitu = { path = "../jitu" }
```

Resolved directly against the filesystem — `find_module_file` (`pata/cli/src/pipeline/resolve.rs`) looks for `<path>/src/<name>.as`. No lockfile/vendoring step involved. This is the one dependency mechanism that works end-to-end today.

### Locally-vendored version dependencies

```toml
[tegemezi]
jitu = "^1.0"
```

A plain version-string dependency resolves **only if** something has already placed its source under `.asili/packages/<name>/src/<name>.as` by some out-of-band means (manually copying it there, a script, etc.) — there is no registry/fetch backend that would populate this automatically. If the vendored path isn't present, resolution falls through remaining candidates and reports `RES002` with the full list of paths it searched.

Resolution order for `leta <name>`, in full: path dependency → vendored package cache (`.asili/packages/<name>/src/<name>.as`) → local `<root>/<name>.as` → `<root>/lib/<name>.as` → `<root>/lib/<name>/mod.as` → stdlib `<root>/lib/std/<name>.asi`.

### Registry and git — not implemented

- **No registry backend anywhere in this codebase.** `pata_package::Resolver::resolve` does no HTTP/network I/O at all — `pata-package`'s `Cargo.toml` has no `reqwest`/`ureq`/any HTTP dependency. A `LockedDependency`'s `source` field is set to `"registry"` or `"git"` based on whether a `git` URL was given, but nothing ever acts on that field to fetch anything — it's descriptive metadata only.
- **No git fetching.** `DependencyTable.git`/`.branch` fields exist on the manifest type and are threaded through, but nothing clones a repository.

## Lockfile (`pata.lock`) and checksums

`pata.lock` is real TOML (`pata_package::LockFile`), generated deterministically by `write_lockfile` and consulted by `compile_project` **in preference to** `pata.toml`'s live `[tegemezi]` when present (mirroring Cargo's `Cargo.lock` precedence — a build with a lockfile resolves against the locked versions, not whatever `pata.toml` currently says).

Structure: `version` (schema version, currently `"1"`), `locked_at` (RFC3339 timestamp), `dependencies` map (name → `{ version, checksum, path, source }`), `local_packages` map (currently always empty from the CLI's side, since `Workspace` isn't wired in).

```toml
[dependencies.hisabati]
version = "^1.2"
checksum = "..."
```

### Checksum: what it actually hashes

```rust
fn compute_checksum(name: &str, version: &str) -> String {
    let input = format!("{}@{}", name, version);
    // SHA-256, truncated to first 16 hex chars
}
```

**This hashes the `name@version` string, not any actual package content/bytes.** It's deterministic and guards against `pata.lock` silently drifting from what `pata.toml` currently declares (same narrow role as a version pin) — but it is **not a content-integrity check**: two different directories vendored under `.asili/packages/<name>/` for the same `name@version` would produce identical checksums. A separate `workspace_checksum()` (SHA-256 over all per-dependency checksums) exists and is tested but has no caller in `pata/cli` today.

A re-run of `pata jenga`/`pata ongeza` that produces a byte-identical dependency set preserves the previous `locked_at` timestamp rather than churning it.

## Directory layout (`pata_package::Paths`)

- `.asili/` — package-manager state
- `.asili/packages/` — vendored external package sources (populated out-of-band, not by any `pata` command)
- `.asili/kilele/` — build cache
- `kilele/` — build artifacts (what `pata jenga` actually emits into)
- `lib/`, `src/` — project source roots

## Summary: what to actually rely on today

| Mechanism | Works? |
|---|---|
| Path dependencies (`{ path = "..." }`) | Yes — resolves directly against the filesystem |
| Vendored version dependencies (manually placed under `.asili/packages/`) | Yes, but only if you vendor the source yourself first |
| Lockfile generation/reuse | Yes — real TOML, deterministic, SHA-256 name@version checksums |
| Registry-based version resolution | **No** — no registry backend exists |
| Git dependencies | **No** — no fetch mechanism exists |
| `pata ondoa` (remove a dependency) | Yes — writes/regenerates `pata.toml`/`pata.lock` |
| Multi-package `[workspace]` | **Wired into `pata jenga`** (via `find_workspace_root`); `pata ongeza` still not workspace-aware |
| `fetch_git`/`hash_dir` (real git clone + content hash) | Real code exists in `pata_package`, but **`pata ongeza` doesn't call it yet** |
