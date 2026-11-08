# Wasm Driver

The Wasm driver is `driver/wasm` (crate `asili-wasm`) — a thin layer that runs Asili source in a WebAssembly environment. Marked **done** in [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md), verified with real execution under Node's WASI loader and wasm-bindgen JS glue, not just compilation.

Source: [wasm-driver-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/wasm-driver-design.md)

It depends directly on `asili-lexer`, `asili-parser`, and `asili-evaluator`. Each program is lowered to bytecode and compiled by `nguvu` into a wasm module of its own, which the page instantiates beside the build (`globalThis.asili_nguvu_load`). There is no tree-walking interpreter in either target.

## Two targets, one crate

`driver/wasm/Cargo.toml` defines two Cargo features, each mapped straight through to a same-named feature on `asili-evaluator`:

| Feature | Target | Mechanism |
|---|---|---|
| `wasm-browser` | `wasm32-unknown-unknown` | Pulls in `wasm-bindgen` and `serde-wasm-bindgen` (both `optional = true`); enables `asili-evaluator/wasm-browser`, which routes stdout/stderr to `console.log`/`console.error`. |
| `wasm-wasi` | `wasm32-wasip1` | Enables `asili-evaluator/wasm-wasi` only — **no extra dependency, no `wasi` crate anywhere** in either `Cargo.toml` (confirmed by reading both in full). Rust's `std` already has first-class support for `wasm32-wasip1`, so `println!`/`eprintln!`/`std::fs`/stdin work unmodified; the feature exists only to stop the evaluator from special-casing `target_arch = "wasm32"` when the WASI target is what's actually running. |

`core/evaluator/Cargo.toml` also adds a `wasm32`-only dependency on `getrandom` with the `js` feature, needed so `rand` can call `crypto.getRandomValues` via wasm-bindgen's JS glue on `wasm32-unknown-unknown` (a no-op for `wasm32-wasip1`, which has native WASI random support).

## Why the feature lives on `core/evaluator`, not just `driver/wasm`

`core/evaluator/src/platform.rs` is a small I/O shim (`write_stdout`/`write_stderr`/`read_stdin`) that builtins call into instead of using `println!`/`eprintln!`/`std::io::stdin` directly. The same `asili-evaluator` crate has to build for two different `wasm32` targets with fundamentally different I/O mechanisms — a Cargo feature on `driver/wasm` alone can't change how `core/evaluator`'s own builtin functions behave, since features are additive per-crate. The gating has to live as a feature on `core/evaluator` itself; `driver/wasm` just forwards to it via its own same-named features.

`platform.rs` handles three cases:

1. **Non-wasm32, or wasm32 with `wasm-wasi`** — std's `println!`/`eprintln!`/`stdin().read_line` work correctly as-is.
2. **wasm32 with `wasm-browser` and not `wasm-wasi`** — `write_stdout`/`write_stderr` call `console.log`/`console.error` through a `#[wasm_bindgen] extern "C"` block. `read_stdin` returns `Err(EvalError::Panic("omba: stdin haipatikani kwenye kivinjari"))` — there is no stdin in a browser, so this is an explicit error, not a silent no-op.
3. **wasm32 with neither feature** — the historical silent-no-op default: `write_stdout`/`write_stderr` do nothing, `read_stdin` returns an error. Keeps an unconfigured `wasm32-unknown-unknown` build compiling and running (just without real I/O) if `asili-evaluator` is built for wasm32 without picking either feature.

Other builtins gate the same three ways on the same `cfg` conditions: `core/evaluator/src/builtins/majira.rs` (time), `builtins/mfumo.rs` and `builtins/runtime.rs` (system/env info). `builtins/neno.rs` gates on bare `target_arch = "wasm32"` without the wasi carve-out.

## File I/O on wasm32: explicit errors, not silent no-ops

`core/evaluator/src/builtins/faili.rs` (`soma_faili`, `andika_faili`, `ongeza`, `vipo`, `futa`, `ukubwa`) gates each builtin the same way:
- `#[cfg(any(not(target_arch = "wasm32"), feature = "wasm-wasi"))]` — real `std::fs`.
- `#[cfg(all(target_arch = "wasm32", not(feature = "wasm-wasi")))]` — i.e. browser, with or without `wasm-browser` — returns an explicit `Value::Tokeo(Err(...))` carrying a message like `"soma_faili: haipatikani kwenye kivinjari"` ("not available in the browser"), rather than silently no-oping.

The two exceptions are `vipo` (exists-check) and `ukubwa` (file size), which can't return a `Tokeo` given their existing signatures (`Ukweli`/`Namba`), so they fall back to `false`/`0.0` on an unconfigured wasm32 build — still distinguishable from a real result, just not via the `Tokeo` error channel the other four use.

This matches the general principle established across the Wasm driver: WASI gets real file I/O, browser does not — file access has no browser equivalent, unlike stdout/stderr which map onto `console.log`/`console.error`.

## Entry points

Two plain-Rust functions in `driver/wasm/src/lib.rs`, both `Result<(), String>`, independent of any binding layer:

- **`run_source(source: &str) -> Result<(), String>`** — tokenize, parse, `run_main(&module, vec![])`. **Single-module only**: any `leta` import is left unresolved and its exports just won't be found (no error at this layer).
- **`run_bundle(entry_name: &str, modules: &HashMap<String, String>) -> Result<(), String>`** — multi-module, in-memory bundler. Looks up `entry_name` in `modules`, parses it, then does an in-memory worklist walk: for each unresolved `leta` target, look it up in `modules`, parse it, queue its own imports, repeat. An import with no matching entry in `modules` is **silently skipped** (`let Some(source) = modules.get(&name) else { continue }`) — not an error, same "unresolved import" behavior as `run_source`. Once every reachable module is parsed, it calls `asili_parser::merge_modules(&entrypoint, &parsed)` once against the full resolved map and runs the result.

### `run_bundle` vs. the CLI's disk-based resolver

`run_bundle` is the filesystem-less counterpart to `pata/cli/src/pipeline/resolve.rs`'s `resolve_all`/`find_module_file` — same job (turn `leta` imports into a merged, evaluable `Module`), different source of truth:

| | `driver/wasm::run_bundle` | `pata/cli`'s `resolve_all` |
|---|---|---|
| Module source | in-memory `HashMap<String, String>` (name → source), supplied by the host | disk, via `find_module_file`: path deps, vendored `.asili/packages/`, local `<root>/<name>.as`, `lib/`, stdlib `.asi` |
| Missing import | silently skipped | reported as diagnostic `RES002` with full searched-path list |
| Cycle detection | **none** — a `while let Some(name) = pending.pop()` worklist dedups via `parsed.contains_key`, so a cycle just terminates instead of being flagged | explicit, diagnostic `RES001` |
| Merge step | single call to `merge_modules` against the whole resolved map after the worklist drains | same `merge_modules` call, reachable via `resolve.rs`'s `merge_for_eval` |

**They do share the actual merge logic.** `run_bundle` calls `asili_parser::merge_modules` (`core/parser/src/module_merge.rs`) directly — the same function `pata/cli`'s `merge_for_eval` delegates to. The module doc comment confirms this is deliberate: "Shared by `pata/cli`'s disk-based resolver ... and `driver/wasm`'s in-memory bundler, so the merge rules ... live in exactly one place." Concretely: public functions/structs/traits (or the selective list from `leta X::{a, b}`), every module-level `thabiti` constant regardless of visibility, and every impl block from an imported module are merged identically whether the module text came from disk or an in-memory map — the same export/visibility bugs or fixes apply to both drivers.

## Host bindings

`driver/wasm/src/lib.rs`, gated `#[cfg(all(target_arch = "wasm32", feature = "wasm-browser"))]`:

- `#[wasm_bindgen] pub fn run(source: &str) -> Result<(), JsValue>` — wraps `run_source`, converting the `String` error to `JsValue::from_str`.
- `#[wasm_bindgen(js_name = runBundle)] pub fn run_bundle_js(entry_name: &str, modules: JsValue) -> Result<(), JsValue>` — converts the incoming `JsValue` (a JS object/Map-like value) to `HashMap<String, String>` via `serde_wasm_bindgen::from_value`, then calls `run_bundle`.

For WASI, `driver/wasm/src/bin/asili_wasi.rs` is a standalone binary target: `asili_wasi <faili.as>` reads the file from disk (real `std::fs`, since the binary runs under a WASI host with filesystem access granted), calls `asili_wasm::run_source`, maps `Ok`/`Err` to `ExitCode::SUCCESS`/`FAILURE` with the error printed to stderr. **Single-module only** — no `run_bundle` binary/CLI wiring exists for WASI (a multi-module WASI program would need a way to supply the `modules` map, which the binary doesn't currently expose — e.g. no directory-walk to build one from a `src/` tree).

## Tests

`driver/wasm/src/lib.rs`, plain `#[cfg(test)]` unit tests (run **natively**, not compiled to wasm32 — no `wasm-bindgen-test` harness present):

- `run_source_minimal_kuu` — a `kuu` function with an empty body just containing `rejesha`; asserts `run_source` succeeds.
- `run_bundle_resolves_multi_module_leta` — two in-memory modules (`kuu` importing `mathutil`, which declares `thabiti PI: Namba = 3.14`); the entry constructs a struct literal using the imported constant. Asserts cross-module constant resolution works through the in-memory bundler.
- `run_bundle_missing_entry_is_an_error` — calling `run_bundle("kuu", &HashMap::new())` (entry itself absent) returns `Err` containing `"kuu"` — the one case `run_bundle` **does** report as an error (the entry module, unlike a transitive import, must be present).

No test exercises the `wasm-browser`/`wasm-wasi` `#[wasm_bindgen]`/binary-target code paths directly (feature-gated to actual wasm32 builds); `run_source`/`run_bundle` are target-agnostic Rust, so the unit tests cover their logic without a wasm32 target or JS host.

## Known gaps

- **No `run_bundle` equivalent for the WASI binary** (`asili_wasi`) — single-file only.
- **No cycle detection in `run_bundle`'s import walk** — a self-importing module pair just terminates via the `parsed` dedup rather than being flagged, unlike the CLI's `RES001`.
- **A missing import module is silently skipped** in both `run_source` (implicitly) and `run_bundle` (explicitly) — no equivalent of the CLI's `RES002` diagnostic with a searched-path list; a Wasm host gets no feedback about *why* a name didn't resolve.
- **`#[sharti(lengo = "wasm")]` filtering is a `pata/cli` pipeline pass** (`pata/cli/src/pipeline/sharti.rs`) — `driver/wasm` does **not** run it. Source handed to `run_source`/`run_bundle` directly (bypassing `pata jenga --lengo wasm`) still contains any `#[sharti(lengo = "native")]`-gated items; they simply won't be filtered out before evaluation. This only matters if such an item is actually reachable from `kuu` and does something target-inappropriate — it type-checks and evaluates fine either way, since the evaluator has no `#[sharti]` awareness of its own.
- `driver/wasm/README.md`'s I/O description is stale relative to `platform.rs`'s current three-way `wasm-browser`/`wasm-wasi`/unconfigured split — it still describes `chapisha`/`majira`/`vigezo`/`pata_env` as using "spec-compliant stubs" on wasm32 without mentioning the split added since.

## See also

- [Package-Management](Package-Management) — `module_merge.rs`'s merge rules, shared verbatim with `run_bundle`.
- [Architecture](Architecture) — where `driver/wasm` sits in the overall workspace layout.
- [Design Decisions](Design-Decisions) — the `#[sharti(...)]` conditional-compilation mechanism `driver/wasm` doesn't run.
