All sample programs live under [`examples/`](https://github.com/Asili-Programming/Asili/tree/main/examples). Each is a standalone Asili project (`pata.toml` + `src/kuu.as`) except `cross_package`, which is two packages (`mathutil` + `app`).

## Running an example

The pattern used by the examples' own READMEs:

```bash
cd examples/<name>
cargo run -p pata-cli -- jenga --tenda
```

(`cross_package` is the exception — run from its nested `app/` directory; see below.) If `pata` is installed on your `PATH`, drop the `cargo run -p pata-cli --` prefix.

## All examples

| Example | What it demonstrates | Key concepts |
|---|---|---|
| `phase1_interactive` | Interactive REPL-style demo: reads a name via `omba`, prints the current time, system arch/build flags, and iterates a list with `kila_mmoja`. | `omba`, `sasa`/`umbiza`, `arch`/`ni_debug`/`ni_wasm`, `orodha(...).kila_mmoja(...)` |
| `phase1_modules` | Two structs (`Kisanduku`, `Jozi`) each with a `shughuli ya` impl block; methods take an explicit `self: T` parameter. | `umbo`, `shughuli ya`, method receivers, `jaribu mizizi(...)` |
| `control_structures` | Every control-flow form: `ikiwa`/`au_ikiwa`/`vinginevyo`, `kwa...katika`, `kwa...kutoka...hadi`, `wakati`, `wakati milele` + `vunja`, labeled loops (`lebo`) + `vunja 'label`, `endelea`, `linganisha` (on numbers, `Hamna`, and via `Jozi` access), local `thabiti`, `tupa`, and `?` propagation. | `ikiwa`/`au_ikiwa`/`vinginevyo`, `kwa`, `wakati milele`, `lebo`/`vunja`, `endelea`, `linganisha` |
| `unary_ops` | Every unary operator pushed to edge cases: numeric negation (`-`), logical NOT (`siyo`, chained up to 4x), bitwise NOT (`siyo_biti`), precedence vs. binary minus, and interaction with `jaribu`. | `-`, `siyo`, `siyo_biti`, operator precedence |
| `binary_ops` | Every binary and assignment operator (`+ - * / % **`, comparisons, `na`/`au`, `na_biti`/`au_biti`/`xor_biti`, shifts, `+= -= *= /=`) plus precedence and edge cases (shift clamping, div-by-zero, NaN equality). | full operator table, precedence, short-circuit `na`/`au` |
| `all_types` | Every primitive and container type pushed on basics and edge cases: `Namba` (`Ukomo`, `Siyo_Namba`/NaN), `Neno` (grapheme vs. byte length via `urefu`/`biti_ngapi`), `Ukweli`, `Herufi`, `Orodha`, `Kamusi`, `Jozi`, `Chaguo` (`Hamna`), `Tokeo`, structs. | all primitive/collection types, `Hamna`, grapheme vs. byte length |
| `data_structures` | Systematic coverage of `Orodha`/`Kamusi`/`Jozi`/struct/`Chaguo`/`Tokeo`/`Neno` limits and gaps — indexing, negative-index clamping, empty collections, key-type restrictions, struct immutability, mutation-only-through-identifier rules. | `Orodha`, `Kamusi`, `Jozi`, struct value semantics, `?` propagation |
| `asi_sample` | Minimal project using `.asi` interface imports (`leta mfumo`, `leta hisabati`) from the stdlib interface registry; demonstrates `chapisha`/`onyo`/`makosa` stream separation (stdout vs. stderr). | `.asi` interfaces, `leta`, stdout/stderr stream semantics |
| `namba_kuu` | Arbitrary-precision integer (`Namba_Kuu`) and decimal (`Namba_Sahihi`) arithmetic beyond `f64` precision. | `Namba_Kuu`, `Namba_Sahihi` |
| `seti` | `Seti<T>` (unique-value set) with `ongeza`/`ondoa`/`ina`/`urefu`/`orodha`. | `Seti<T>` |
| `faili` | File handles that auto-close on scope exit, plus a `Kumbukumbu<T>` heap box. | `Faili`, `Mkondo`, `Kumbukumbu<T>`, scope-based resource cleanup |
| `kasha_gc` | Opt-in reference-counted shared wrapper `Kasha_GC<T>`: `.shirikisha()` to share, `.idadi()` for refcount, `.pata()`/`.weka()` for access, refcount drops on `tupa`. | `Kasha_GC<T>`, reference counting |
| `sambamba` | Concurrency primitives: `tenda` (real OS-thread spawn), `njia()` (channel, `tx`/`rx`), `fungo` (mutex) with explicit `funga`/`fungua` locking; also shows that `Kasha_GC<T>` cannot cross into a `tenda`-spawned thread. | `tenda`, `subiri_tenda`, `njia`/`NjiaTx`/`NjiaRx`, `fungo` |
| `cross_package` | A `[tegemezi]` path dependency: package `app` imports a struct and a public constant from sibling package `mathutil` via `leta mathutil`. | `[tegemezi]` path deps, `leta <package>`, `umma` (public) visibility |
| `habari-esp32` | Builds strict code for Xtensa LX6 and links it into an ESP-IDF firmware that prints over serial. | ESP32 target, `#[salama]`, firmware linking |
| `blink-esp32` | Drives and reads an ESP32 GPIO pin, waits and measures elapsed time using `ubao`; firmware entry point is Asili `#[wazi] kuu`. | `ubao`, GPIO, device clock, ESP-IDF |
| `sifa` | Trait (`sifa`) method-signature completeness checking via `shughuli ya X kwa Trait`. | `sifa`, trait conformance checking |
| `astar` | A* pathfinding over a 5×5 grid: Manhattan-distance heuristic, open list as `Orodha<Jozi<Namba,Namba>>`, g-costs/parents as `Kamusi<Neno,Namba>`/`Kamusi<Neno,Neno>` keyed by stringified coordinates, path reconstruction by walking `parents` back to the start. | `Kamusi`, `Jozi`, nested `wakati` loops, `?` indexing, string-keyed maps as a workaround for tuple keys |

`test_syntax.as` (at `examples/test_syntax.as`, not its own project) is a standalone syntax-highlighting sampler: arithmetic/comparison/logical/bitwise operators, a struct with member access, control flow, the `#[jaribio]` and `#[sharti(os = "linux", toleo = 1)]` attributes, and list iteration.

## Closer look at four examples

### astar — pathfinding with map-based state

The open list holds `Jozi<Namba, Namba>` grid coordinates; since Asili has no tuple-keyed maps, g-costs and parents are tracked in `Kamusi<Neno, Namba>`/`Kamusi<Neno, Neno>` keyed by a comma-joined string built with `kama Neno`:

```
weka key = (px kama Neno) + KITENGANISHI + (py kama Neno)
weka g = gcosts.pata(key).angu(1000000.0)
weka h = manhattan(px, py, goalx, goaly)
weka f = g + h
```

`.angu(default)` supplies a fallback when `.pata()` (map lookup) returns `Hamna`. Path reconstruction walks the `parents` map backward from the goal key to `FUNGUO_MWANZO` ("0,0"), printing each coordinate along the way.

### cross_package — path dependencies across packages

`mathutil/src/mathutil.as` exports a public constant and struct:

```
thabiti PI: Namba = 3.14

umma umbo Punkt { x: Namba, y: Namba }
```

`app/src/kuu.as` consumes them via `leta mathutil`:

```
leta mathutil
leta matumizi

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
  weka p = Punkt { x: PI, y: 1.0 }
  chapisha("punkt.x=" + (p.x kama Neno))
}
```

`umma` marks `Punkt` as public so it's visible outside its defining package. Run from the nested project: `cd examples/cross_package/app && pata jenga --tenda`.

### sambamba — threads, channels, and mutexes

A worker function runs on a real OS thread and sends its result back over a channel:

```
kazi mfanyakazi(tx: NjiaTx<Namba>, n: Namba) -> Tupu {
    weka jumla = n * n
    jaribu (tx.tuma(jumla))
}

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    weka p = njia()
    weka tx = p.kwanza()
    weka rx = p.pili()

    weka id = jaribu (tenda("mfanyakazi", tx, 7))
    weka jibu = jaribu (rx.pokea())
    chapisha("7*7 kutoka kwa uzi: " + (jibu kama Neno))
    jaribu (subiri_tenda(id))
```

`tenda(fn_name, args...)` spawns the named function on a new thread and returns a `Tokeo` handle id; `subiri_tenda` joins it. The example also proves a safety boundary: passing a `Kasha_GC<T>` value into `tenda` is rejected at the call, since `Kasha_GC`/`Faili`/`Mkondo` values cannot cross into a spawned thread — the example matches on the resulting `Tokeo::Kosa` to show the expected error.

### kasha_gc — reference-counted sharing

```
weka a = kasha_gc_unda(0.0)
weka b = a.shirikisha()

b.weka(42.0)
chapisha("a.pata() baada ya b.weka(42.0): " + (a.pata() kama Neno))

chapisha("idadi ya kushiriki: " + (a.idadi() kama Neno))
tupa b
chapisha("idadi baada ya tupa b: " + (a.idadi() kama Neno))
```

`.shirikisha()` creates a second handle (`b`) sharing the same backing cell as `a`; writing through `b` is visible through `a`. `.idadi()` reports the live share count, which drops when `b` goes out of scope via `tupa`.

## See also

- [Getting Started](Getting-Started) for the `pata njozi` / `pata jenga` / `pata jaribu` workflow used to run these.
- [Concurrency and Async](Concurrency-and-Async) for more on `tenda`/`njia`/`fungo`.
- [Data Structures](Data-Structures) for `Orodha`/`Kamusi`/`Jozi`/`Seti`/`Kasha_GC` semantics.
