Normative source: [docs/design/package-manager-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/package-manager-design.md) · [docs/spec/06-tooling-and-ecosystem.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/06-tooling-and-ecosystem.md) · [docs/howto/05-add-dependency.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/05-add-dependency.md)

# Package Management

**Status headline: dependency management is real.** `pata ongeza` fetches (git clone, or a real
local registry lookup), content-hashes what it fetched (SHA-256 over the actual bytes, not a
`name@version` string), and `pata jenga` re-verifies that hash against `pata.lock` before every
build — a tampered or swapped `.asili/packages/<name>/` directory is a hard build error, not a
silent pass. Registry dependencies resolve **transitively** (a package's own declared deps are
fetched and locked too), with real version-conflict detection across the dependency graph.

## One manifest format: `pata.toml`

Every Asili project — single package or workspace root — has exactly one manifest file,
`pata.toml`, parsed with a real TOML library (`load_project_config` in
`pata/cli/src/pipeline/project.rs` uses `toml::Table`, not a hand-rolled line scanner). Swahili
section/key names throughout: `[jumla]`/`jina`/`toleo`/`asili`, `[chanzo]`/`kuingia`,
`[tegemezi]`, `[jenga]`/`lengo`, and `[eneo-kazi]`/`wanachama` for workspace roots (below).

**There is no separate `Asili.toml` file.** An earlier design had the `pata-package` library
define a second, English-keyed manifest dialect (`[package]`/`[dependencies]`/`[workspace]`) for
workspace declarations only. That was retired: `pata.toml` itself gained `[eneo-kazi]`, so a
workspace root and an ordinary project share one manifest file and one syntax.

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
| `[tegemezi]` | `<name> = "<constraint>"` | Dependencies — semver-range constraint (`^1.2`, `>=1.0, <2.0`), or a path/git table |
| `[jenga]` (optional) | `lengo` | Default build target (`native`/`wasm`), overridable with `pata jenga --lengo` |
| `[eneo-kazi]` (workspace roots only) | `wanachama` | List of member directory paths, each with its own `pata.toml` |

`pata njozi` scaffolds this shape; `pata njozi --workspace` scaffolds a workspace root (see below).

## Adding a dependency: `pata ongeza`

```bash
# Registry dependency — resolves against the local index at .asili/registry/
pata ongeza jitu --toleo "^1.0"

# Git dependency — real clone, real content hash, written as a `.pata-version` marker
pata ongeza jitu --git https://example.com/jitu.git
```

`--toleo` accepts a semver-range constraint; default `^0.1`. A plain `pata ongeza <lib>` writes/
updates the `[tegemezi]` entry and resolves it against the local registry index; `--git <url>`
clones the repo for real into `.asili/packages/<name>/` (stripping `.git/`), computes a real
SHA-256 content hash over the fetched tree, and records both the git URL and the fetched version
in `pata.toml`/`pata.lock`.

## Removing a dependency: `pata ondoa`

```bash
pata ondoa jitu
# tegemezi 'jitu' imeondolewa
```

Removes the `[tegemezi]` entry from `pata.toml` and the matching entry from `pata.lock`.

## What resolves, and how

### Path dependencies

```toml
[tegemezi]
jitu = { path = "../jitu" }
```

Resolved directly against the filesystem — no lockfile/vendoring step, no version to choose
between. Not walked transitively (a path dependency's own deps are resolved by `pata_core`'s
module resolver, not the package resolver).

### Git dependencies

```toml
[tegemezi]
jitu = { git = "https://example.com/jitu.git", version = "^1.2" }
```

The vendored copy under `.asili/packages/<name>/` is the only "available version" there is (no
registry lists multiple versions of a specific git source) — its `.pata-version` marker (written
by `pata ongeza --git`) says what was actually fetched, checked against the constraint. Not
walked transitively (no manifest format exists yet for a vendored git tree to declare its own
deps).

### Registry dependencies — real, local, and transitive

```toml
[tegemezi]
jitu = "^1.0"
```

Resolved against a real file-based index at `<root>/.asili/registry/` — one JSON file per
package, each published version carrying a real fetchable source (git URL, or a local path for a
`file://`-style index). The highest version satisfying the constraint is picked, fetched for real
into `.asili/packages/<name>/` on first use, and content-hashed.

**Transitive resolution**: each published version can declare its own dependencies. Resolving a
project's own `[tegemezi]` also walks and locks every registry dependency those packages declare,
breadth-first — not just what the project wrote directly. Every constraint seen for a given
package name (whether from the project itself or from two different transitive dependents)
accumulates; a single version must satisfy all of them at once, or resolution fails with a named
conflict rather than one dependent's requirement silently overwriting another's.

Resolution order for `leta <name>`, in full: path dependency → vendored package cache
(`.asili/packages/<name>/src/<name>.as`) → local `<root>/<name>.as` → `<root>/lib/<name>.as` →
`<root>/lib/<name>/mod.as` → stdlib `<root>/lib/std/<name>.asi`.

## Workspaces: `[eneo-kazi]`

```toml
# Workspace root pata.toml
[jumla]
jina = "mradi"
toleo = "0.1.0"
asili = "1.1"

[eneo-kazi]
wanachama = ["core", "lib"]
```

Each member directory (`core/`, `lib/`) has its own ordinary `pata.toml` with its own
`[chanzo]`/`[tegemezi]`. `find_workspace_root` walks upward from a starting directory for a
`pata.toml` with a non-empty `[eneo-kazi]`; `pata jenga --workspace-info` prints the discovered
root and member list. `pata njozi --workspace` scaffolds this shape directly. `pata ongeza` itself
is **not** workspace-aware yet — it still resolves against the single project's own `pata.toml`,
so adding a dependency to a workspace member means running `pata ongeza` inside that member's own
directory.

## Lockfile (`pata.lock`), checksums, and integrity verification

`pata.lock` is real TOML (`pata_package::LockFile`), generated deterministically by
`write_lockfile` and consulted by `compile_project` **in preference to** `pata.toml`'s live
`[tegemezi]` when present (mirroring Cargo's `Cargo.lock` precedence).

```toml
[dependencies.hisabati]
version = "1.2.3"
checksum = "3a7bd3e2360a3d..."  # real SHA-256 over the fetched content
source = "registry"
```

**Content hash, not a name/version placeholder.** Every fetchable dependency (git, registry) gets
a real SHA-256 hash (`fetch::hash_dir`) over the actual fetched file tree. Path dependencies (no
fetchable content of their own — live local source) still get a checksum field for schema
uniformity, but it's a hash of the name/version string, not a meaningful integrity check.

**Verified before every build, not just written once.** `pata jenga` calls
`verify_lockfile_integrity` before compiling: it re-hashes every vendored git/registry
dependency's on-disk content and compares against what `pata.lock` recorded at fetch time. A
mismatch — someone hand-edited or swapped a `.asili/packages/<name>/` directory after it was
fetched — is a hard build error naming the affected dependency and both hashes, not a silent pass.
This is the actual security property a lockfile exists for.

A re-run of `pata jenga`/`pata ongeza` that produces a byte-identical dependency set preserves the
previous `locked_at` timestamp rather than churning it.

## Directory layout (`pata_package::Paths`)

- `.asili/` — package-manager state
- `.asili/packages/` — vendored external package sources (git clones, registry fetches)
- `.asili/registry/` — the local registry index (one JSON file per package)
- `kilele/` — build artifacts (what `pata jenga` actually emits into)
- `lib/`, `src/` — project source roots

## Summary: what to actually rely on today

| Mechanism | Works? |
|---|---|
| Path dependencies (`{ path = "..." }`) | Yes — resolves directly against the filesystem |
| Git dependencies (`pata ongeza --git`) | Yes — real clone, real content hash, verified at every build |
| Registry dependencies | Yes — real local file-based index, real fetch + content hash |
| Transitive registry dependencies | Yes — breadth-first walk with real version-conflict detection |
| Lockfile generation/reuse/integrity verification | Yes — real TOML, deterministic, content-hash re-checked before every build |
| `pata ondoa` (remove a dependency) | Yes |
| Multi-package workspaces (`[eneo-kazi]` in `pata.toml`) | Yes — one manifest file/syntax for leaf and root projects |
| Hosted/remote registry | **No** — the registry index is local/file-based only, no HTTP client anywhere in `pata-package` |
| Workspace-aware `pata ongeza` | **No** — still resolves against the single project's own `pata.toml` |
