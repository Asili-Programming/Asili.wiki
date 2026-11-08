Normative source: [docs/spec/05-standard-library.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/05-standard-library.md)

# Standard Library

Asili's stdlib is split into **Msingi** (core, `no_std`-compatible, default-imported) and **Mfumo** (system, OS-dependent, requires `leta mfumo`). Individual modules are pulled into scope with `leta <moduli>` (e.g. `leta hisabati`). The Phase I interpreter resolves several modules as **builtin** (no `.asi` file needed on disk — `hisabati`, `mfumo`, etc. work via `leta` alone); the same surface is also mirrored as `.asi` interface stubs under `lib/std/`.

## Module reference

| Module | Category | Purpose | Key functions | Status |
|---|---|---|---|---|
| `msingi` | Core | Prelude — always in scope, no `leta` needed | `orodha`, `kamusi`, `jozi`, `tokeo`, `kosa`, `chaguo`, constants `KWELI`/`SIYO_KWELI`/`TUPU`; also `Seti<T>` and `Kumbukumbu<T>` | Implemented |
| `hisabati` | Core | Math | `jumla`, `tofauti`, `zao`, `gawio`, `duara`, `kipeo`, `mizizi`, `absolute` | Implemented |
| `neno` (String methods) | Core | String ops (methods on `Neno`, not a `leta`-able module) | `.urefu()`, `.biti_ngapi()`, `.unganisha()`, `.kata()`, `.tafuta()`, `.herufi_kwa(i)` | Implemented |
| `orodha` (List methods) | Core | List ops (methods on `Orodha<T>`) | `.ongeza()`, `.ondoa()`, `.kila_mmoja()` | Implemented |
| `kasha_gc` | Core, opt-in | Reference-counted shared value (`Rc<RefCell<Value>>`) | `kasha_gc_unda(v)`, `.shirikisha()` | Implemented (opt-in via `leta kasha_gc`) |
| `mfumo` | System | System/env + I/O + `Faili`/`Mkondo` resource handles + JSON + networking | `chapisha`, `omba`, `soma_faili`, `andika_faili`, `vigezo`, `pata_env`, `toka`, `faili_fungua`, `mkondo_unganisha`, `mkondo_sikiliza`, `mkondo_tumikia`, `mkondo_tumikia_http`, `tls_sanidi`, `kwa_json`, `kutoka_json` | Implemented |
| `matumizi` | System | I/O (per README's module table) | `chapisha`, `onyo`, `makosa`, `paparika`, `omba` | Implemented |
| `faili` | System | Filesystem | `soma_faili`, `andika_faili`, `ongeza`, `vipo`, `futa`, `ukubwa` | Implemented |
| `majira` | System | Time | `sasa`, `majira`, `sekunde`, `kutoka_sekunde`, `umbiza`, `lala` | Implemented |
| `runtime` | System | Runtime info | `toleo`, `jina_os`, `arch`, `ni_debug`, `ni_wasm`, `mazingira`, `muda_wa_kuanza` | Implemented |
| `sambamba` | System | Concurrency | `tenda`, `subiri_tenda`, `njia`, `fungo` | Implemented (see [Concurrency and Async](Concurrency-and-Async)) |
| `syscall` | System | Raw syscall access | `syscall` (needs a `#[wazi]` grant, SEM121) | **Status: stub only** — the grant is enforced; the call returns `0` |
| `ubao` | System | Virtual board: pins and a clock in the host, for teaching and tests | `ubao_andika`, `ubao_soma` (need `#[wazi]`), `ubao_subiri`, `ubao_saa` | Implemented on `develop`, not in a tagged release |
| `kiungo` | System | FFI | `saza_kiungo`, `wito_kiungo` | **Status: stub only** — both exported functions unconditionally return `Err` |
| `safu`/`pakia` | Data | Tensors, linear algebra, data loading | `safu.umbo`, `safu.zao_dot`, `safu.geuza`, `pakia.csv`, `pakia.jozi` | Design-only — spec'd in `05-standard-library.md`, not confirmed implemented |

The README's module table (`msingi, mfumo, majira, matumizi, faili, hisabati, runtime, syscall, kiungo, sambamba`) is the canonical top-level list; `neno`/`orodha`/`kasha_gc` are core-module *concepts* exposed as methods/opt-in constructors rather than separate `leta` targets.

---

## Hisabati (Math)

Always available once `leta hisabati` is used. `Namba` arithmetic follows IEEE 754; fixed-width `Biti*`/`uBiti*` operators wrap deterministically.

- **Infallible:** `jumla(a, b)`, `tofauti(a, b)`, `zao(a, b)` — basic arithmetic.
- **Fallible** (return `Tokeo<Namba, Kosa>`): `gawio(a, b)`, `kipeo(n, p)`, `mizizi(n)`.
- **Infallible helpers:** `duara(n)` (rounding), `absolute(n)` (absolute value).
- **Constants:** `Ukomo` (positive infinity), `Siyo_Namba` (NaN).

```asili
leta hisabati
weka jibu = jumla(2, 3)          // 5
weka nusu = jaribu (gawio(10, 2)) // Tokeo<Namba, Kosa> — jaribu unwraps or propagates
```

Domain-checked functions (`mzizi`, `faktoriali`, `baki`, `logi*`, `asini`, `akosini`, `akosini_h`, `atanjenti_h`) return a plain `Neno` error string on failure (not a struct), matching `gawio`/`mizizi`/`kipeo`/`upeo`.

## Neno (String)

- `neno.urefu()` — length in **grapheme clusters**.
- `neno.biti_ngapi()` — length in **bytes**.
- `neno.unganisha()`, `.kata()`, `.tafuta()`, `.badilisha()`, `.gawanya()`.
- `neno.herufi_kwa(i) -> Chaguo<Herufi>` — grapheme-indexed per-character access (matches `.urefu()`'s counting).

## Orodha (List/Array)

- `orodha.ongeza()`, `.ondoa()`, `.kila_mmoja()`.
- Index assignment `a[i] = val` works (bounds-checked, in-place replacement).

Note: `a.kila_mmoja(f)` currently requires the callback as a **string literal** (`a.kila_mmoja("f")`) — there are no first-class function values yet, so a bare function reference (`a.kila_mmoja(f)`) fails to compile.

## Kasha_GC\<T\> (opt-in managed memory)

Not default-imported — requires `leta kasha_gc`. A minimal `Rc<RefCell<Value>>` wrapper. Sharing is explicit via `.shirikisha()` (like Rust's `Rc::clone`); a plain `weka b = a` still moves. **Not** a tracing/cycle-collecting GC — a self-referential `Kasha_GC<T>` leaks, by design.

```asili
leta kasha_gc
weka a = kasha_gc_unda(1.0)
weka b = a.shirikisha()   // explicit shared handle
```

**Escape hatch for reference cycles**: `kasha_gc_dhaifu(kgc) -> Kasha_GC_Dhaifu<T>` downgrades to a weak reference that does **not** itself count toward the strong refcount; `.imarisha() -> Chaguo<Kasha_GC<T>>` upgrades back (`Hamna` once every strong handle has already dropped). Holding the weak reference in one side of a cycle — e.g. a child struct's back-pointer to its parent — lets the strong count still reach zero.

```asili
weka parent = kasha_gc_unda(1.0)
weka dhaifu = kasha_gc_dhaifu(parent)   // does not increment parent's strong count
linganisha dhaifu.imarisha() {
    Chaguo::Kuna(kgc) => { chapisha("bado hai") }
    Chaguo::Hamna => { chapisha("tayari imekufa") }
}
```

---

## Mfumo (System)

Requires `leta mfumo`. OS-dependent.

### Ingizo/Tokeo (I/O)

- `chapisha(ujumbe)` — print to stdout.
- `omba(swali)` — read from stdin with prompt.
- `soma_faili(njia)`, `andika_faili(njia, data)`.

### Mazingira (Environment)

- `mfumo.majira()`, `mfumo.vigezo()`, `mfumo.pata_env(jina)`, `mfumo.toka(kodi)`.

### Resource handles: Faili, Mkondo, Kumbukumbu\<T\>

Explicit handle types that own an OS/hardware resource and release it on drop. `Faili`/`Mkondo` are available via `leta faili`/`leta mfumo`; `Kumbukumbu<T>` is always in scope via `msingi`.

```asili
weka f = jaribu (faili_fungua("data.txt", "soma"))  // Tokeo<Faili, Neno>
weka maudhui = jaribu (f.soma())                     // Tokeo<Neno, Neno>
f.funga()                                            // idempotent no-op if already closed
```

- **`Faili`** — `faili_fungua(njia, hali) -> Tokeo<Faili, Neno>`; `hali` is `"soma"`, `"andika"`, or `"ongeza"`. Methods: `.soma() -> Tokeo<Neno, Neno>`, `.andika(data: Neno) -> Tokeo<Tupu, Neno>`, `.funga() -> Tupu`.
- **`Mkondo`**, **`MkondoSikilizaji`** (listener + bounded worker pool), and **TLS/HTTP framing** now have their own dedicated page — see [Networking and HTTP](Networking-and-HTTP).
- **`Kumbukumbu<T>`** — heap box, no OS resource. `kumbukumbu_unda(thamani) -> Kumbukumbu<T>`; `.pata() -> T` reads a clone. No `.weka()` in-place mutator — reassign the whole binding instead.

`Faili` and `Mkondo` close their OS handle on scope exit via a real `Drop` impl on the handle wrapper — fires on explicit `tupa`, explicit `.funga()`, or ordinary block/function exit, uniformly.

`Inasomeka` (readable) / `Inandikika` (writable) are seeded built-in `Sifa` (traits) that `Faili`/`Mkondo` satisfy **by fiat** (matching method names/signatures), not via a checked `impl` block — no generic-over-trait function parameters exist yet (no trait-object `Value`).

### JSON

```
kwa_json(thamani) -> Tokeo<Neno, Neno>
kutoka_json(neno) -> Tokeo<Kamusi<Neno, Unknown>, Neno>
```

Serializes/parses a `Value` ↔ JSON string. Resource handles and concurrency primitives (`Kasha_GC<T>`, `Faili`, `Mkondo`, `NjiaTx`/`NjiaRx`/`Fungo`, `TlsUsanidi`) are rejected — none have a JSON representation. Full detail (per-variant encoding, the exclusion-set rationale, depth-guard) on [Networking and HTTP](Networking-and-HTTP).

---

## Concurrency and async

See the dedicated [Concurrency and Async](Concurrency-and-Async) page for `tenda`/`njia`/`fungo` (implemented, including a bounded-channel variant) and `sawia`/`subiri` (not started).

## Error model

- **Success:** `Tokeo::Sawa(thamani)`.
- **Failure:** `Tokeo::Kosa(maelezo)`.
- `Chaguo::Kuna(v)` / `Chaguo::Hamna` for optional values.
- Panic (`paparika`) is reserved for unrecoverable conditions. Recoverable stdlib errors use `Tokeo<T, E>`, resolved via `linganisha` or `jaribu`/`?`.

## Data / Takwimu na Safu (design-only)

Tensor/linear-algebra primitives (`safu.umbo`, `safu.zao_dot`, `safu.geuza`, `safu.kawaida`, `safu.gradienti`) and data loading (`pakia.csv`, `pakia.jozi`, `pakia.gawanya`) are described in the spec's "Moduli ya Takwimu na Safu" section. **Status: not confirmed implemented** — treat as design surface, not a working module, unless verified against current source.

## Ubao (virtual board)

A host-side board: pins and a clock that exist only in the process, so a run is reproducible. `leta ubao` brings in:

| Function | Meaning |
|---|---|
| `ubao_andika(pini: Namba, hali: Ukweli) -> Tupu` | Drive pin `pini`. Needs a `#[wazi]` grant. |
| `ubao_soma(pini: Namba) -> Ukweli` | Read pin `pini` from the scenario's scripted levels (`SIYO_KWELI` where the scenario says nothing). Needs a `#[wazi]` grant. |
| `ubao_subiri(ms: Namba) -> Tupu` | Advance the board clock by `ms` milliseconds. No wall time. |
| `ubao_saa() -> Namba` | The board clock in milliseconds, from 0 at the start of each run. |

```asili
leta ubao

#[wazi]
kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    ubao_andika(3, kweli)
    ubao_subiri(10)
    weka a = ubao_soma(3)
    chapisha("saa " + (ubao_saa() kama Neno) + " ms")
}
```

Every pin write, pin read and clock step is an event (number, kind, pin, level, time). A negative pin, or a level that is not `Ukweli`, is an error. In the browser playground the events reach the Bodi pepe panel.

**Status:** implemented on `develop`. The design is in [`peripheral-io-design.md`](https://github.com/Asili-Programming/Asili/blob/develop/docs/design/peripheral-io-design.md); on a device, pins are not yet driven.

## Hardware / Nguvu (inside `wazi`, design-only)

`vuta_vifaani`, `anwani_ya`, `tenga_kumbukumbu`, `piga_pini`, and typed handles `Pini`/`Bafa<T>` are spec'd for hardware-level access inside `wazi` blocks. **Status: design-only** — part of Phase IV's hardware/`wazi` surface, not general-purpose stdlib available today.
