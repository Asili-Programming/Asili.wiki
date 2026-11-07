# Data Shapes and Memory

Covers the four "data shapes" types (`Seti<T>`, `Namba_Kuu`, `Namba_Sahihi`, `Mfululizo<T>`), the opt-in `Kasha_GC<T>` managed-memory wrapper, the `Faili`/`Mkondo`/`Kumbukumbu<T>` resource handles, and the language's ownership/move model. `Seti`, `Namba_Kuu`, `Namba_Sahihi`, `Kasha_GC<T>`, and `Faili`/`Mkondo`/`Kumbukumbu<T>` are all implemented and verified with tests, per [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md); `Mfululizo<T>` is not. Status is flagged per-section below.

Sources: [data-shapes-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/data-shapes-design.md), [kasha-gc-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/kasha-gc-design.md), [faili-mkondo-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/faili-mkondo-design.md), [docs/spec/04-type-system.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/04-type-system.md).

## `Seti<T>` — implemented

`Value::Seti(HashSet<MapKey>)` (`core/evaluator/src/value/mod.rs`), reusing the same `MapKey` type `Kamusi<K,V>` already uses for hashable keys.

- **Constructors:** `seti(v1, v2, ...)` (variadic) and `seti_tupu()` (`core/evaluator/src/builtins/seti.rs`), mirroring `orodha(...)`/`kamusi_tupu()`.
- **Methods** (hardcoded dispatch arms in `core/evaluator/src/eval/expr.rs`, like every other builtin collection): `.ongeza(v) -> Tupu`, `.ondoa(v) -> Ukweli` (was a member removed?), `.ina(v) -> Ukweli` (contains), `.urefu() -> Namba`, `.clona()`, `.orodha() -> Orodha<T>` (materialize into a list, since `kwa...katika` iteration has no direct `Seti` support). Mutation (`.ongeza`/`.ondoa`) follows `Kamusi.ingiza`'s existing pattern: clone-modify-then-`rt.env.set()` back into the receiver's binding — not true interior mutability.
- **Iteration order:** unspecified, shipped with std `HashSet` as-is. No `IndexSet` dependency taken.
- **Always in scope via `msingi`** — no `leta seti` gate, matching `Kumbukumbu<T>`'s decision, unlike `Kasha_GC<T>`'s opt-in one.
- **A real arity-checking gotcha found while implementing:** `seti`'s `FnContract` (`core/parser/src/builtins.rs`) declares `params: vec![]` like `orodha`'s contract, but the analyzer's stdlib-call arity check (`SEM046`) rejects any call whose arg count doesn't match `params.len()`. `orodha`'s variadic-ness is a hardcoded `name == "orodha"` special case in `core/parser/src/semantic/analyzer.rs`, not a general "this contract is variadic" flag — `seti` needed the identical hardcoded exception (`name == "orodha" || name == "seti"`) added to compile at all. There's no systematic variadic mechanism; any future variadic stdlib function needs the same special-cased treatment.

Tests: `core/evaluator/tests/seti.rs`. End-to-end example: `examples/seti/`.

## `Namba_Kuu` / `Namba_Sahihi` — implemented

`Value::NambaKuu(num_bigint::BigInt)` / `Value::NambaSahihi(bigdecimal::BigDecimal)` (`core/evaluator/src/value/mod.rs`).

**Construction** — no literal syntax; exclusively via fallible parse functions gated behind `leta hisabati`:
- `namba_kuu_kutoka(neno) -> Tokeo<Namba_Kuu, Neno>`
- `namba_sahihi_kutoka(neno) -> Tokeo<Namba_Sahihi, Neno>`

Each parses a decimal-digit string via the underlying crate's own `FromStr`.

**Casting:**
- `Namba -> Namba_Kuu` / `Namba -> Namba_Sahihi` is **infallible** (widening). `Namba_Kuu` truncates toward zero; `Namba_Sahihi` uses `BigDecimal::from_f64` so the exact IEEE-754 value round-trips rather than a lossy decimal-string reformat.
- `Namba_Kuu -> Namba` / `Namba_Sahihi -> Namba` is **fallible**: `Chaguo<Namba>`, reusing the same fallible-cast pattern as `Biti8`-style narrowing casts.

**Widening/narrowing arithmetic semantics** (`core/evaluator/src/value/numeric.rs`'s `big_numeric_binary_op`, checked before falling through to plain `binary_f64`):
- A plain `Namba` operand widens infallibly to match whichever big type the other side is.
- Two `Namba_Kuu` operands (or `Namba_Kuu` mixed only with `Namba`) **stay in exact integer arithmetic** — they do not get silently promoted to decimal.
- A `Namba_Sahihi` on either side promotes both operands to `BigDecimal`.
- `/` and `%` by zero return `EvalError::DivByZero` (a distinct code path from ordinary `Namba` division, which no longer special-cases zero itself — see [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md)'s division-by-zero fix, bug #8).
- `**` uses `BigInt::pow(u32)` / `BigDecimal::powi(i64)` — integer exponents only; neither crate defines a general fractional big-number power.

**The semantic analyzer needed the identical extension separately** — its own `Expr::Binary`/`BinaryOp::Add` type-checking in `core/parser/src/semantic/analyzer.rs` is a wholly separate code path from the evaluator's runtime dispatch, and required its own `Namba_Kuu`/`Namba_Sahihi`-aware arm before the plain-`Namba` checks, or `weka a: Namba_Kuu = ...; a + a` would be rejected at compile time (`SEM033`) despite the evaluator supporting it fine at runtime. Likewise `Expr::Cast` type inference previously hardcoded `fallible = s.starts_with("Biti") || s.starts_with("uBiti")` (target-type-name only, no source-type awareness) — a `Namba_Kuu -> Namba` cast's static type came out as `Namba` even though the runtime value was `Chaguo(Namba)`; the analyzer now also checks the source expression's inferred type when the target is `Namba`.

Test coverage: `core/evaluator/tests/namba_kuu_sahihi.rs`, notably `namba_sahihi_addition`, which asserts `0.1 + 0.2 == 0.3` **exactly** — no `f64` rounding artifact, the entire point of the type.

## `Mfululizo<T>` (Slice) — not implemented

> **Status: type-recognized only, no runtime backing. Genuinely blocked, not merely unstarted.**

`core/parser/src/semantic/types.rs`'s `parse_value_type` recognizes `Mfululizo<T>` syntax and produces a real `ValueType::Mfululizo(Box<ValueType>)` (matching `ast.rs`'s `Display` impl round-tripping it back to `Mfululizo<T>` syntax) — so `weka s: Mfululizo<Namba> = ...` type-checks as far as the annotation goes. But `core/evaluator/src/value/mod.rs` carries an explicit TODO naming exactly what's missing, and there is no `Value::Mfululizo` variant, no constructor, no literal syntax — nothing the evaluator could ever produce or operate on.

The blocker is real, not just scheduling: a slice is fundamentally a *borrowed view* into an `Orodha`'s backing storage, and building `Value::Mfululizo` before real reference/lifetime semantics exist means either:
- **Fake it with `Rc`** — `Mfululizo(Rc<[Value]>)`, giving slice-like read access without true borrowing, at the cost of an extra allocation/indirection and no real aliasing-safety guarantee beyond what `Rc` provides. This was deliberately **not** chosen as a stopgap (see [Roadmap](Roadmap)) — `Mfululizo` is meant to be the first real user of proper reference semantics once that work lands, not a workaround.
- **Wait for real references** — implement `Mfululizo<T>` only once `Rejeo<T>`'s runtime backing exists, which is itself gated on the Phase III lifetime-inference strategy decision (decided in principle — region-based inference with a narrow `muda M` annotation surface — but not yet implemented; see [Design Decisions](Design-Decisions)).

## `Kasha_GC<T>` — opt-in reference-counted wrapper, implemented

`Kasha_GC<T>` is a minimal, opt-in reference-counted shared wrapper — the concrete realization of the "managed/GC modules" concept from the execution-and-roadmap spec. **It is not a tracing or cycle-collecting garbage collector.** It's `Rc<RefCell<Value>>` with four methods, layered on top of (not replacing) the language's default ownership/move semantics.

### Why it exists

Every other `Value` in the interpreter has deep-copy clone semantics — `weka b = a` **moves** `a` by default. `Kasha_GC<T>` is the escape hatch for the one case ownership can't express cleanly: multiple live bindings that need to observe each other's mutations to the same underlying value, without hand-rolling reference semantics.

### The `Value` variant

```rust
// core/evaluator/src/value/mod.rs
KashaGC(Rc<RefCell<Value>>),
```

No new refcounting/sharing plumbing was needed beyond adding this one variant:
- **Sharing:** `Value::clone()` on a `KashaGC` is `Rc::clone` — cheap, sharing the allocation. Every read of a `weka`-bound variable already clones its `Value` when used, so `weka b = a.shirikisha()` naturally produces two `Rc` handles to the same `RefCell`.
- **Refcounting:** `tupa`/scope-exit already drops the `Value` normally, dropping the `Rc` and decrementing its strong count via ordinary Rust ownership — no custom drop glue was written for `KashaGC` specifically.

**Equality is by identity, not contents:**

```rust
(Value::KashaGC(a), Value::KashaGC(b)) => Rc::ptr_eq(a, b),
```

Two handles are `==` iff they share the same underlying allocation — comparing contents via `RefCell`'s own equality would risk a panic if either handle is currently mutably borrowed, and identity comparison better matches the intuitive meaning anyway.

### Opt-in wiring

`Kasha_GC<T>` is not in the default prelude — three places gate it behind explicit `leta kasha_gc`:

1. **Module whitelist** — `core/parser/src/builtins.rs`'s `BUILTIN_MODULE_NAMES` includes `"kasha_gc"`.
2. **Semantic analyzer's allowed-import list** — accepts `"kasha_gc"` as a valid `leta` target.
3. **Export table** — `kasha_gc_exports()` registers exactly one function, `kasha_gc_unda(v) -> Kasha_GC<T>`. Everything else (`.pata()`, `.weka()`, `.shirikisha()`, `.idadi()`) is an instance method reached through method dispatch, not the module-import mechanism.

A program using `Kasha_GC<Namba>` without `leta kasha_gc` fails to compile with the same "unknown module" diagnostic any other unimported builtin module produces (`kasha_gc_requires_explicit_import` test).

### Methods

| Method | Evaluator behavior | Return type |
|---|---|---|
| `.pata()` | `cell.try_borrow().map(\|v\| v.clone())` — a **snapshot clone** of current contents, not a live view. Panics if the cell is currently mutably borrowed. | `T` |
| `.weka(v)` | `cell.try_borrow_mut()`, overwrites the slot. Panics if already borrowed (only reachable via nested calls, since the interpreter is single-threaded). | `Tupu` |
| `.shirikisha()` | `Rc::clone(cell)` — the explicit, **only** sanctioned way to get a second handle to the same allocation. | `Kasha_GC<T>` |
| `.idadi()` | `Rc::strong_count(cell) - 1` (the `-1` corrects for the receiver's own temporary clone during the method call). Reports the number of live handles a caller would actually observe. | `Namba` |

Deliberately **no `.tupa()`/explicit-drop method** — an existing `tupa <jina>` statement already removes the binding, dropping the `Value`, dropping the `Rc`, decrementing the count through ordinary Rust ownership.

### `weka b = a` vs. `.shirikisha()` — a real, documented gotcha

Plain `weka b = a` still **moves** `a` under the language's default ownership rules — wrapping a value in `Kasha_GC<T>` does **not** silently turn `=` into a sharing operation. Sharing is only achieved via the explicit `.shirikisha()` call, deliberately modeled on Rust's `Rc::clone()` convention. This was a considered design choice: making `Kasha_GC<T>` "just work" with plain `=` would make its aliasing behavior invisible at the call site and would special-case one type's move semantics against the rest of the language.

### Panics, not silent corruption, on `RefCell` conflicts

`.pata()`/`.weka()` use `try_borrow`/`try_borrow_mut` (not the panicking `borrow`/`borrow_mut`), so a conflict surfaces as the interpreter's normal `EvalError::Panic` with a Swahili message (`"kasha_gc: pata: tayari inatumika..."`) through the same error channel `paparika` uses — not an unrecoverable Rust-level `BorrowError`/process abort.

### Not a tracing/cycle-collecting GC — the documented gotcha

**A self-referential `Kasha_GC<T>` leaks by design.** If a `KashaGC`'s contents transitively hold a `KashaGC` handle back to itself, the underlying `Rc` strong count never reaches zero, so the cell is never freed. This is a known, accepted limitation of the reference-counting approach — cycle detection/collection was explicitly out of scope for this minimal version. **If a program needs cyclic shared structures, `Kasha_GC<T>` as it exists today is the wrong tool.**

### Tests

`core/evaluator/tests/kasha_gc.rs`: `two_handles_share_a_mutation`, `refcount_increases_on_share_and_decreases_on_drop`, `refcount_reflects_two_live_shares`, `pata_returns_a_snapshot_not_a_live_view`, `kasha_gc_requires_explicit_import`, `equality_is_by_shared_identity_not_contents`, `weka_mutates_through_any_live_handle`. End-to-end: `examples/kasha_gc/src/kuu.as`.

## `Faili` / `Mkondo` / `Kumbukumbu<T>` — resource handles, implemented

Resource handles own an underlying OS or heap resource and release it deterministically on drop, via a **real Rust `Drop` impl on the handle wrapper type** — not an `Env`-level hook.

### Why a destructor mechanism was the first decision, not the types

The obvious approach — mirror `Kasha_GC<T>`'s "no special drop glue needed" story — does not work here, and confirming why came before writing any type code:

`Env::drop` (`core/evaluator/src/env.rs`) is `scope.remove(name)`, called only from explicit `tupa`. But **`Env::pop_scope`** — called at ordinary block/function exit — is a bare `self.scopes.pop()`, which drops the whole `HashMap<String, Value>` directly and **never calls `Env::drop`**. A destructor hook placed on `Env::drop` would only fire for explicit `tupa`, silently leaking any `Faili`/`Mkondo` that goes out of scope the normal way — the overwhelmingly common case, since most files aren't explicitly `tupa`'d.

**The fix:** don't hook `Env`/`Stmt::Drop` at all. Give the OS-handle wrapper type its own real Rust `Drop` impl, so cleanup fires automatically whenever the wrapping `Value`'s Rust-level ownership ends — via `pop_scope`'s bare `HashMap` teardown, via explicit `tupa`, or via panic-unwind — because all three paths end in ordinary Rust value drop regardless of which one removed the last reference.

### The `Value` variants

```rust
// core/evaluator/src/value/mod.rs
Faili(Rc<RefCell<FailiHandle>>),
Mkondo(Rc<RefCell<MkondoHandle>>),
Kumbukumbu(Box<Value>),

pub struct FailiHandle(pub Option<std::fs::File>);
impl Drop for FailiHandle {
    fn drop(&mut self) { let _ = self.0.take(); }
}

pub struct MkondoHandle(pub Option<std::net::TcpStream>);
impl Drop for MkondoHandle {
    fn drop(&mut self) { let _ = self.0.take(); }
}
```

- **`Rc<RefCell<_>>`, not `Arc<Mutex<_>>`** — the interpreter is single-threaded by construction today, so there's no need to pay thread-safety cost for a value that can't cross a thread boundary yet (and indeed, `Faili`/`Mkondo` are explicitly rejected from crossing the `tenda` thread boundary — see [Concurrency-and-Async](Concurrency-and-Async)).
- **`Option<File>`/`Option<TcpStream>`, not a bare handle** — lets `.funga()` (explicit close) and the `Drop` impl share one code path (`.take()`), making double-close a safe no-op instead of a panic or double-free.
- **`Kumbukumbu(Box<Value>)` has no destructor, deliberately** — it owns no OS resource; plain `Box` drop and ordinary move/clone semantics are sufficient.

**Equality is by identity for `Faili`/`Mkondo`** (same reasoning as `Kasha_GC`'s `Rc::ptr_eq`): two handles are `==` iff they're the same underlying OS resource. `Kumbukumbu` is structural (`Box<Value>`'s own `PartialEq`).

### Not opt-in — a deliberate deviation from `Kasha_GC<T>`'s pattern

The spec places resource handles directly under the existing `Mfumo`/`Faili` sections, with no opt-in framing:

- `faili_fungua` is exported from the **existing** `"faili"` module — reachable via the same `leta faili` a program already needs for `soma_faili`/`andika_faili`.
- `mkondo_unganisha` is exported from the **existing** `"mfumo"` module — reachable via `leta mfumo`.
- `kumbukumbu_unda` is exported from **`msingi`** — always in scope, no `leta` needed at all, same as `orodha()`/`kamusi()`/`jozi()`.

No new entries were needed in the builtin-module whitelists — both already contained `"faili"`/`"mfumo"`.

### Methods

| Type | Method | Behavior | Return type |
|---|---|---|---|
| `Faili`/`Mkondo` | `.soma()` | Reads via `Read::read_to_string`. `Tokeo(Kosa(...))` on I/O error or already-closed. | `Tokeo<Neno, Neno>` |
| `Faili`/`Mkondo` | `.andika(data)` | Writes via `Write::write_all`. Same error handling. | `Tokeo<Tupu, Neno>` |
| `Faili`/`Mkondo` | `.funga()` | `cell.borrow_mut().0.take()` — explicit close, idempotent. | `Tupu` |
| `Kumbukumbu<T>` | `.pata()` | `(**v).clone()` — a clone of the boxed value. | `T` |

**`Kumbukumbu<T>` deliberately has no `.weka()`.** A method call's receiver is always an evaluated, owned *clone* of whatever `Env::get` returned for the binding — true for every builtin method call in this interpreter. For `Kasha_GC<T>`, mutating through that clone still works because the clone is an `Rc` pointing at the same shared `RefCell`. `Kumbukumbu<T>`'s `Box<Value>` has no such sharing — mutating the local clone's box would be invisible to the original binding. Rather than ship a method that looks like it mutates but doesn't, `Kumbukumbu<T>` supports only `.pata()` (read) and whole-value reassignment (`weka k = kumbukumbu_unda(newval)`). In-place mutation through a shared handle is exactly what `Kasha_GC<T>` is for — the two types are not meant to converge.

### Constructors

- `faili_fungua(njia: Neno, hali: Neno) -> Tokeo<Faili, Neno>` — `hali` is `"soma"`, `"andika"`, or `"ongeza"`; an unrecognized `hali` returns `Tokeo(Kosa(...))` rather than panicking.
- `mkondo_unganisha(anwani: Neno) -> Tokeo<Mkondo, Neno>` — connects a TCP **client** stream (e.g. `"127.0.0.1:8080"`). No listening-socket/server variant exists.
- `kumbukumbu_unda(thamani) -> Kumbukumbu<T>` — wraps `thamani` in a new box.

`Faili`/`Mkondo` satisfy the `Inasomeka`/`Inandikika` traits **by fiat** — same method names/signatures, not via a real checked `impl` — since builtin `ValueType`s dispatch through hardcoded Rust match arms that never reach the `module.impls` lookup the trait-completeness checker walks.

### Tests

`core/evaluator/tests/faili.rs` — notably **`scope_exit_without_explicit_tupa_still_closes_the_handle`**, which is the test that actually proves the design decision above: opens a file inside an inner block with no `tupa`/`.funga()`, lets it fall out of scope normally, then confirms a second open/write/read round-trips cleanly (which would not be reliable if the first handle's `Drop` hadn't already released the OS resource). Also: `explicit_funga_closes_the_handle`, `faili_requires_leta_faili`, `unknown_mode_returns_kosa`, `double_funga_is_a_safe_no_op`. `core/evaluator/tests/mkondo.rs` mirrors the same shape against a real local `TcpListener`. `core/evaluator/tests/kumbukumbu.rs` covers `.pata()` and the no-`leta`-needed default. End-to-end: `examples/faili/src/kuu.as`.

## Ownership and move semantics

Asili uses ownership and borrowing as its default memory model, per [docs/spec/04-type-system.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/04-type-system.md):

- Every value has a single owner; assignment and argument passing **move** ownership by default, unless the type implements `Nakala` (Copy).
- After a move, the previous binding may no longer be used.
- **Borrowing** (`azima` for immutable, `azima_tenda` for mutable) desugars to `Rejeo<T>`/`Rejeo_Tenda<T>`. Aliasing rules: many immutable borrows or one mutable borrow at a time, never both.
- **Drop (`tupa`):** owner going out of scope drops the value deterministically; `tupa` drops it early and the binding cannot be used afterward.
- Types implementing `Nakala` may be copied implicitly in some contexts; other types must be explicitly cloned via `.nakala()`.

**Compile-time-only today:** the semantic analyzer already tracks per-binding `moved`/`mut_borrowed`/`imm_borrows` state (`core/parser/src/semantic/analyzer.rs`'s `Binding` struct) with real diagnostics (`SEM040`–`SEM044`) — a working compile-time move-checker. **But the evaluator still clones everything regardless** (`eval/expr.rs`'s `BorrowImm`/`BorrowMut` TODO) — move/borrow rules are enforced at compile time with no runtime backing yet. This is unblocked by the lifetime-inference decision (see [Design Decisions](Design-Decisions)) but not yet built; it's also the reason `Mfululizo<T>` remains stuck (above).

Lifetimes are inferred by default; explicit annotations are only required when references cross complex structural boundaries (stored in `umbo` fields, or returned from functions with non-obvious relationships).
