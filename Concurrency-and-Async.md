Normative source: [docs/spec/05-standard-library.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/05-standard-library.md#concurrency-primitives-tenda-njia-fungo) · design docs: [concurrency-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/concurrency-design.md), [concurrency-async-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/concurrency-async-design.md)

# Concurrency and Async

## Status summary

| Feature | Status |
|---|---|
| `tenda` / `njia` / `fungo` (concurrency) | **Implemented** — real OS threads, real channels, real mutex |
| `sawia` / `subiri` (async) | **Not started** — no executor/runtime exists |

Concurrency is implemented via `leta sambamba`, backed by `core/evaluator/src/builtins/sambamba.rs`. The module name stayed `sambamba`; only the function names were renamed to match the spec's vocabulary (`anza_mwendo` → `tenda`, `subiri_mwendo` → `subiri_tenda`).

## Scheduling model: 1:1 OS threads

A resolved decision, not a stopgap: **one Asili `tenda` spawns exactly one real OS thread** via `std::thread` — not M:N green threads multiplexed onto a scheduler. M:N would need a real cooperative/preemptive scheduler with per-thread stack growth, a substantially larger undertaking. See [docs/spec/08-resolved-decisions.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/08-resolved-decisions.md).

## The primitives

### `tenda` — spawn

```
tenda(kazi_jina, hoja...) -> Tokeo<Namba, Neno>
```

Spawns the named **module-level** `kazi` on a new OS thread; returns a handle id (as `Namba`) wrapped in `Tokeo`. Arguments must be `Send`-safe — `Kasha_GC<T>`, `Faili`, `Mkondo` (or anything transitively containing one) are **rejected with `Kosa`**, not silently allowed and not undefined behavior.

Important: **the spawned function's own return value does not come back through `subiri_tenda`.** Only success/panic status crosses back (`Tokeo<Tupu, Neno>`). To get a result out of a spawned function, send it through a `njia` channel.

### `subiri_tenda` — join

```
subiri_tenda(id) -> Tokeo<Tupu, Neno>
```

Joins the thread and reports whether it finished cleanly or panicked.

### `njia` — channel

```
njia() -> Jozi<NjiaTx<T>, NjiaRx<T>>
tx.tuma(v) -> Tokeo<Tupu, Neno>       // send
rx.pokea() -> Tokeo<T, Neno>          // receive, blocking; Kosa once every sender is dropped
```

`njia()` itself is infallible — a channel can't fail to construct.

**Bounded variant**: `njia_na_kikomo(kikomo: Namba) -> Jozi<NjiaTxBounded<T>, NjiaRxBounded<T>>` — same `.tuma()`/`.pokea()` contract, except `.tuma()` **blocks** once `kikomo` unread items are already buffered, instead of growing memory without limit the way the unbounded `njia()` does under a producer faster than its consumer. Added as a separate constructor alongside `njia()`, not a change to its existing unbounded behavior.

```asili
weka p = njia_na_kikomo(1.0)   // buffer of 1
weka tx = p.kwanza()
weka rx = p.pili()
jaribu (tx.tuma(1.0))   // fills the buffer, returns immediately
// a second tx.tuma(...) here would block until something calls rx.pokea()
```

### `fungo` — mutex/lock

```
fungo(thamani) -> Tokeo<Fungo<T>, Neno>   // wraps a Send-safe value
f.pata() -> T                             // atomic lock+read+unlock
f.weka(v) -> Tupu                         // atomic lock+write+unlock
f.funga() -> Tupu                         // explicit lock (for holding across multiple ops)
f.fungua() -> Tupu                        // explicit unlock
```

`.pata()`/`.weka()` are self-contained and safe to use — no way to observe an intermediate locked-but-not-acted-on state. `.funga()`/`.fungua()` are for holding a lock across several operations; calling `.fungua()` with no matching prior `.funga()` is a **programming error, reported as a panic** (not silently corrupting state, but also not statically prevented — this is the one acknowledged soundness gap in the design, backed only by a runtime check).

## Why this needed a separate `SendValue` type

`Value` (the evaluator's runtime value type) holds `Rc`-based interior-mutable variants (`KashaGC`, `Faili`, `Mkondo`) that are deliberately not `Send`. Rust's `thread::spawn` requires `F: Send + 'static`, checked at the **static type** level — so even after `tenda` validates at runtime that its arguments don't contain a non-Send variant, a closure merely *capturing* a `Vec<Value>` still fails to compile as a `thread::spawn` argument.

The fix: `SendValue`, a structural mirror of `Value` that simply has no `KashaGC`/`Faili`/`Mkondo`/`Kumbukumbu` variant — unconditionally `Send` by construction, checked by the compiler rather than by a runtime convention that could silently rot as new `Rc`-based variants get added. `Value::try_into_send(&self) -> Option<SendValue>` converts recursively, returning `None` the first time it hits a non-Send variant anywhere in the structure (so a `Faili` buried inside an `Orodha` inside a `Struct` field is caught). An `unsafe impl Send` shortcut was considered and explicitly rejected on the grounds that its soundness would depend on every future `Rc`-based variant remembering to be added to an exhaustive checker — three such variants were added in one work session alone.

`NjiaTx`/`NjiaRx` hold `Arc<Mutex<mpsc::Sender/Receiver<SendValue>>>` (not `Value`-typed) for the same reason — wrapping a non-`Send` `Value` in `Arc<Mutex<_>>` doesn't make the whole thing `Send`. `Fungo`'s manual lock/unlock pair needed `parking_lot`'s `RawMutex` (via `lock_api`), since `std::sync::Mutex`'s guard can't span two separate calls the way `.funga()`/`.fungua()` require.

## Real example (`examples/sambamba/src/kuu.as`)

```asili
leta sambamba
leta matumizi
leta kasha_gc

kazi mfanyakazi(tx: NjiaTx<Namba>, n: Namba) -> Tupu {
    weka jumla = n * n
    jaribu (tx.tuma(jumla))
}

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    // tenda + njia: spawn a real OS thread, get its result back over a channel.
    weka p = njia()
    weka tx = p.kwanza()
    weka rx = p.pili()

    weka id = jaribu (tenda("mfanyakazi", tx, 7))
    weka jibu = jaribu (rx.pokea())
    chapisha("7*7 kutoka kwa uzi: " + (jibu kama Neno))
    jaribu (subiri_tenda(id))

    // fungo: a mutex-protected shared value.
    weka hesabu = jaribu (fungo(0.0))
    hesabu.weka(100.0)
    chapisha("fungo: " + (hesabu.pata() kama Neno))

    // Explicit funga/fungua for holding the lock across two operations.
    hesabu.funga()
    hesabu.fungua()

    // Kasha_GC<T>/Faili/Mkondo cannot cross into a tenda-spawned thread.
    weka g = kasha_gc_unda(1.0)
    linganisha tenda("mfanyakazi", g, 1) {
        Tokeo::Sawa(_) => { chapisha("hii haipaswi kutokea") }
        Tokeo::Kosa(ujumbe) => { chapisha("kama ilivyotarajiwa: " + ujumbe) }
    }
}
```

Run it:

```bash
cd examples/sambamba
pata jenga --tenda
```

## Cross-thread rejection

`Kasha_GC<T>`, `Faili`, `Mkondo` values (or anything transitively containing one, checked recursively) passed as `tenda` arguments or wrapped in `fungo(...)` are rejected with a `Tokeo::Kosa(...)` naming the problem — not a compile error, not undefined behavior. `Kasha_GC<T>` deliberately stays `Rc`-based (single-threaded) rather than growing an `Arc`-based variant. If you need to share a `Kasha_GC<T>`'s value across threads, unwrap it via `.pata()` and put it in a `fungo` instead.

## Async: `sawia` / `subiri`

**Status: not implemented.** The spec's own ordering constraint is explicit: *"no async without runtime"* — an async executor is separate, larger work that hasn't started, even though the concurrency primitives it would build on are now done and stable. `subiri` (not `subiri_tenda`) is reserved specifically for the future `await` keyword — this is why the concurrency join function is named `subiri_tenda` rather than the more obvious `subiri`, avoiding a spec-vocabulary collision.

No further semantics (executor model, `Future`-equivalent `Value` variant, poll vs. callback) are decided yet. Do not write example code assuming `sawia`/`subiri` work today.

## Tests

`core/evaluator/tests/sambamba.rs` covers: spawn/join round trip, unknown-function and bad-handle-id error paths, channel send/receive (in-process and across a real spawned thread), channel-closed-on-drop behavior, both `Fungo` access patterns plus the `.fungua()`-without-`.funga()` panic case, and the `Kasha_GC`-cannot-cross-`tenda` rejection.
