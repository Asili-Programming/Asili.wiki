Normative source: [docs/spec/05-standard-library.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/05-standard-library.md) · design docs: [faili-mkondo-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/faili-mkondo-design.md), [http-server-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/http-server-design.md), [tls-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/tls-design.md), [http-framing-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/http-framing-design.md), [json-codec-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/json-codec-design.md)

# Networking and HTTP

## Status summary

| Feature | Status |
|---|---|
| `Mkondo` TCP client | **Implemented** — `mkondo_unganisha`, `.soma()`/`.andika()`/`.funga()`/`.soma_bailisi()` |
| `MkondoSikilizaji` listener + bounded worker pool | **Implemented** — `mkondo_sikiliza`, `mkondo_tumikia` |
| TLS | **Implemented** — `tls_sanidi`, via `rustls` |
| HTTP/1.1 framing | **Implemented** — `mkondo_tumikia_http` |
| `Value` ↔ JSON codec | **Implemented** — `kwa_json`/`kutoka_json` |
| HTTP/2, chunked encoding, pipelining, `100-continue` | **Not implemented** — explicit, documented scope cuts |

This whole area started from one architectural question — could Asili serve as an HTTP backend? — answered with a direct source-verified survey, then built in dependency order: the JSON codec first (a request/response body needs a wire format), then a structured internal error type (`EvalError::Coded` — an interpreter-internal classification, not an Asili-facing type; see [Design Decisions §9.12](Design-Decisions#912-http-server-shaped-stack-mkondo-listener-structured-errors)), then the listener/pool, then TLS, then HTTP framing on top. See [http-server-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/http-server-design.md) for the connecting narrative across all of it.

## `Mkondo` — TCP client stream

```
mkondo_unganisha(anwani) -> Tokeo<Mkondo, Neno>
```

Connects a client TCP stream to `anwani` (e.g. `"127.0.0.1:8080"`). Requires `leta mfumo`.

```asili
leta mfumo
weka m = jaribu (mkondo_unganisha("127.0.0.1:8080"))
jaribu (m.andika("habari"))
weka jibu = jaribu (m.soma())
m.funga()
```

- `.soma() -> Tokeo<Neno, Neno>` — reads until the peer closes the connection (EOF). The original, still-correct primitive for "read everything the other side sends, then they're done."
- `.andika(data: Neno) -> Tokeo<Tupu, Neno>` — writes bytes.
- `.funga() -> Tupu` — explicit close, idempotent (closing an already-closed handle is a safe no-op).
- `.soma_bailisi(kikomo: Namba) -> Tokeo<Neno, Neno>` — **one bounded, non-EOF-seeking read**, up to `kikomo` bytes. Added specifically because `.soma()`'s read-to-EOF semantics can't support a protocol like HTTP/1.1 keep-alive, which must read exactly one message and then read again on the same connection without the peer ever closing it. Returns whatever bytes were actually available — possibly fewer than `kikomo`, possibly an empty `Neno` on a zero-byte read that isn't itself an error.

`Mkondo` closes its underlying OS handle on scope exit via a real `Drop` impl (not just on explicit `tupa`/`.funga()`) — see [Standard-Library](Standard-Library)'s resource-handle section for the general mechanism `Faili` shares.

## `MkondoSikilizaji` — listening socket + bounded worker pool

```
mkondo_sikiliza(anwani) -> Tokeo<MkondoSikilizaji, Neno>
```

Binds a listening TCP socket. Not consumed directly with methods — passed to one of two worker-pool entry points:

```
mkondo_tumikia(sikilizaji, kazi_jina, idadi_ya_nyuzi, tls: Chaguo<TlsUsanidi>) -> Tokeo<Tupu, Neno>
mkondo_tumikia_http(sikilizaji, kazi_jina, idadi_ya_nyuzi, tls: Chaguo<TlsUsanidi>) -> Tokeo<Tupu, Neno>
```

Both spawn `idadi_ya_nyuzi` **long-lived** worker threads (a fixed-size pool, not one thread per connection) and **block the calling thread forever** — there's no separate stop/handle mechanism. Matches the simplest "the last statement in `kazi kuu` starts the server" shape; stopping the server means stopping the process. `tls` is optional in both — omit it, or pass `Chaguo::Hamna`, for a plaintext listener.

### Why a bounded thread pool, not async

A deliberate, recorded decision, not a stopgap: `mkondo_tumikia`/`mkondo_tumikia_http` extend `sambamba`'s existing 1:1-OS-thread model (see [Concurrency and Async](Concurrency-and-Async)) — a fixed number of worker threads, each running its own `accept()` loop on the shared listener — rather than introducing `tokio` (or any async runtime) as a *second* concurrency substrate alongside `tenda`/`njia`/`fungo`. Rejected specifically to avoid taking an implicit position on how `sawia`/`subiri` (still fully deferred) eventually gets its own runtime. **Ceiling: hundreds of concurrent connections, not tens of thousands** — an accepted, documented tradeoff for reusing existing, already-tested primitives over a rewrite. The pool size is itself the concurrent-connection cap: a fixed N worker threads means at most N connections handled at once; anything beyond that queues in the OS accept backlog rather than spawning unbounded threads (closing the "unbounded thread spawn" resource-exhaustion risk a naive per-connection-thread design would have).

Every accepted connection gets a fixed read/write timeout (30 seconds, not currently configurable) — an unbounded blocking read/write on a stalled or malicious peer would otherwise permanently occupy one of the pool's fixed threads.

A key structural payoff of the fixed pool over per-connection spawning: the accept loop runs **inside** each worker thread, so the accepted socket is constructed and consumed entirely within one thread and never needs to cross Sambamba's `SendValue` boundary the way `tenda`'s spawned-function arguments do.

### `mkondo_tumikia` — raw bytes

`kazi_jina(mkondo: Mkondo) -> Tupu` receives a real, live `Mkondo` handle per accepted connection and owns the whole connection lifecycle itself — the same `.soma()`/`.andika()`/`.funga()`/`.soma_bailisi()` methods the client-side handle exposes, plaintext or TLS transparently.

```asili
leta mfumo
leta matumizi

kazi mtumishi(m: Mkondo) -> Tupu {
    weka ombi = jaribu (m.soma())
    jaribu (m.andika("umetuma bytes " + (ombi kama Neno)))
}

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    weka sikilizaji = jaribu (mkondo_sikiliza("127.0.0.1:7878"))
    jaribu (mkondo_tumikia(sikilizaji, "mtumishi", 4.0))
}
```

Full runnable version: `examples/mkondo_server/`.

### `mkondo_tumikia_http` — HTTP/1.1 framing

A **separate, additive entry point**, not a mode flag on `mkondo_tumikia` — the two have genuinely incompatible `kazi_jina` contracts, so making one function serve both would mean either a runtime-checked union of calling conventions or breaking the already-shipped raw-bytes contract. Here, `kazi_jina(ombi: OmbiHttp) -> JibuHttp` — the framing layer owns request parsing and response writing; `kazi_jina` only computes the response.

```asili
leta mfumo
leta matumizi

umbo OmbiHttp { njia: Neno, anwani: Neno, vichwa: Kamusi<Neno, Neno>, mwili: Neno }
umbo JibuHttp { hali: Namba, vichwa: Kamusi<Neno, Neno>, mwili: Neno }

kazi mtumishi(ombi: OmbiHttp) -> JibuHttp {
    weka vichwa = kamusi()
    linganisha ombi.anwani {
        "/" => { rejesha JibuHttp { hali: 200, vichwa: vichwa, mwili: "karibu" } }
        _ => { rejesha JibuHttp { hali: 404, vichwa: vichwa, mwili: "haipatikani: " + ombi.anwani } }
    }
}

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
    weka s = jaribu (mkondo_sikiliza("127.0.0.1:8080"))
    jaribu (mkondo_tumikia_http(s, "mtumishi", 4.0))
}
```

Full runnable version: `examples/http_server/`.

**`OmbiHttp`/`JibuHttp` are plain `Value::Struct`s at runtime** — the same reflection-friendly pattern the JSON codec uses (a name+field-list pair a generic walk handles, no per-type code). They're checked by **field shape only**, never by struct name — but an Asili program still needs its own matching `umbo OmbiHttp { ... }`/`umbo JibuHttp { ... }` declaration, purely so the semantic analyzer accepts `ombi: OmbiHttp` as a parameter type and type-checks field access against it. The runtime values `mkondo_tumikia_http` constructs never actually go through `umbo`-based construction machinery.

`OmbiHttp` fields: `njia` (method), `anwani` (path), `vichwa` (`Kamusi<Neno, Neno>` headers), `mwili` (body, `Neno`). `JibuHttp` fields: `hali` (status code, `Namba`), `vichwa`, `mwili`.

**Per-connection loop**: parse one request → call `kazi_jina(ombi)` → write a real `HTTP/1.1 <status> ...` response → check the request's `Connection` header (HTTP/1.1 defaults to keep-alive unless `Connection: close`; HTTP/1.0 defaults to close unless `Connection: keep-alive` is explicit) → either parse the next request on the same connection or close it. A parse error writes `400 Bad Request` (or `501 Not Implemented` for chunked requests) and closes — never leaves the connection hanging.

**Explicit scope cuts, not gaps left silently open:**
- **No chunked `Transfer-Encoding`** — a chunked request is detected and rejected with `501`; a `kazi_jina` response body is always a `Neno` already in memory, so the server never needs to *emit* chunked encoding either.
- **No pipelining** — the server never speculatively reads ahead of the current request/response cycle. Correct for effectively all real clients; HTTP/1.1 pipelining is widely unsupported/disabled in practice.
- **No `Expect: 100-continue`** — treated as a plain header, body read immediately. A real gap for large-upload clients that wait for `100-continue`.
- **No HTTP/2** — an entirely different, binary framing protocol; not a "later" extension of this work.

Parsing is via `httparse` (a well-audited, minimal parsing-only crate — no runtime dependency, unlike `hyper`, which pulls in `tokio`); response writing is hand-formatted (no crate needed).

### Handshake/connection-failure isolation

A TLS handshake failure, or one connection's parse/`kazi_jina` error, drops **only that connection** — the worker thread loops back to `accept()` rather than propagating the failure or taking down the whole worker (which would silently shrink the pool).

## TLS

```
tls_sanidi(cheti_njia: Neno, ufunguo_njia: Neno) -> Tokeo<TlsUsanidi, Neno>
```

Loads a PEM certificate chain and private key from disk, via `rustls` — the pure-Rust option, avoiding `native-tls`'s system OpenSSL dependency (which would complicate the WASM/cross-compile story elsewhere in this codebase). Every failure (missing file, malformed PEM, a cert/key that don't match) returns `Tokeo(Kosa(...))`; `tls_sanidi` never panics on bad input.

```asili
leta mfumo

weka tls = jaribu (tls_sanidi("cheti.pem", "ufunguo.pem"))
weka s = jaribu (mkondo_sikiliza("127.0.0.1:8443"))
jaribu (mkondo_tumikia(s, "mtumishi", 4.0, Chaguo::Kuna(tls)))
```

Pass the result **wrapped in `Chaguo::Kuna(...)`** as `mkondo_tumikia`/`mkondo_tumikia_http`'s 4th argument to serve TLS instead of plaintext. (`Chaguo::Kuna(...)` matters here specifically — see the note below.)

`MkondoHandle` became `Option<MkondoStream>` — an enum over plain (`Wazi`) and TLS (`Salama`) backing streams, not a second `Value` variant — so `.soma()`/`.andika()`/`.funga()`/`.soma_bailisi()` needed **zero changes** and are fully TLS-transparent to `kazi_jina`. TLS's protocol-level `close_notify` (required before the underlying socket closes, or the peer's next read errors even though every application byte arrived correctly) is sent automatically on drop.

`rustls`/`rustls-pemfile` are scoped to non-`wasm32` targets only — `mkondo_sikiliza`/`mkondo_tumikia*` are already fully unavailable in a browser (no raw sockets there), and `rustls`'s crypto backend doesn't cross-compile cleanly to `wasm32-unknown-unknown` anyway.

**A note on `Chaguo<T>`, if you're passing a value that's already `Chaguo`-typed**: this interpreter has two distinct runtime representations of `Chaguo` — one from builtins/casts (`Value::Chaguo(Some(_))`), and one from explicit `Chaguo::Kuna(x)` construction syntax. Both are accepted by `mkondo_tumikia`'s `tls` argument. If you're writing a helper that *returns* an optional `TlsUsanidi` you plan to forward, either shape works — just make sure you're constructing one of the two recognized forms, not, say, an `umbo`-based custom optional type.

## `Value` ↔ JSON codec

```
kwa_json(thamani) -> Tokeo<Neno, Neno>
kutoka_json(neno) -> Tokeo<Kamusi<Neno, Unknown>, Neno>
```

Exposed from the existing `mfumo` module (no new `leta` target). `kwa_json` serializes most `Value` variants to a JSON string:

- Scalars, `Orodha`, `Kamusi` (keys stringified), `Chaguo` (unwraps to the inner value or `null`), `Tokeo` (tagged `{"Sawa": ...}`/`{"Kosa": ...}`), `Struct` (flat object of its fields — reflection-friendly, no per-type code needed), `Enum` (`{"aina": variant, "data": ...}`).
- `Namba_Kuu`/`Namba_Sahihi` → JSON **strings**, not numbers — arbitrary precision doesn't round-trip through `f64`.
- `Anuani` (raw memory address) → JSON **string**, deliberately — no safe reason for a client to do arithmetic on it.
- **Rejected, not silently dropped**: `Kasha_GC<T>`, `Faili`, `Mkondo`, `Kumbukumbu<T>`, `NjiaTx`/`NjiaRx`/`Fungo` (and their bounded variants), `TlsUsanidi` — none have a JSON representation. This exclusion set is **stricter than, and independent from**, `SendValue`'s (the concurrency thread-boundary type) — `NjiaTx`/`NjiaRx`/`Fungo` genuinely are `Send`-safe (that's `SendValue`'s whole purpose) but still have nothing to serialize.
- Guards against unbounded recursion (a depth cap) on adversarial/malformed structures — this codec is written with an eventual untrusted network peer as a caller in mind, not only trusted in-program use.

`kutoka_json` parses a JSON string. A JSON object decodes to `Kamusi<Neno, _>` (its declared static return type, `Tokeo<Kamusi<Neno, Unknown>, Neno>`, reflects this — the analyzer can't type-check method calls on a statically-`Unknown` receiver, so a concrete `Kamusi` return is what makes `.pata(...)` on a decoded object actually work). Other JSON shapes (arrays, scalars) still decode correctly at runtime to their natural `Value` counterpart; only their static method/index calls would need an explicit cast, since the declared type can't vary per call site.

**Not supported in this version**: field rename/omit on the wire (a struct's internal field names are used verbatim) — a real, intentionally scoped cosmetic gap, not an oversight.

## Tests

`core/evaluator/tests/mkondo.rs` (client + `.soma_bailisi`), `mkondo_sikiliza.rs` (raw-bytes listener/pool — round trip, concurrent connections within pool size, per-connection timeouts), `mkondo_tls.rs` (a real TLS 1.3 handshake against a self-signed cert generated fresh via `rcgen` at test time — never a static cert/key committed to the repo — plus a plaintext-against-TLS-listener rejection test), `mkondo_http.rs` (request/response round trip, headers/body reaching `kazi_jina`, HTTP/1.1 keep-alive across two requests on one connection, chunked-request rejection, malformed-request rejection, incomplete-body rejection), and `json.rs`/`value/json.rs`'s own unit tests (round-trip per variant, explicit rejection per excluded variant including the `SendValue`-divergence case, depth-limit, `Namba_Kuu`/`Anuani` string-encoding).

All four (client, listener, TLS, HTTP) were additionally verified live against the compiled `pata-cli` binary with real clients (a Python socket script for the raw-bytes case, a minimal Rust `rustls` client for TLS, `curl` for HTTP) — not just the test harness.
