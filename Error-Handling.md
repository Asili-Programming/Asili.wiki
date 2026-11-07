Normative source: [docs/language/05-makosa.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/05-makosa.md) and [docs/spec/08-resolved-decisions.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/08-resolved-decisions.md) (section 9.8, Error propagation)

# Error Handling

Part of the [Language Tour](Language-Tour). See also [Language Basics](Language-Basics),
[Data Structures](Data-Structures), [Type System](Type-System).

Asili uses two built-in types for safe error handling: `Chaguo<T>` (nullable value) and
`Tokeo<T,E>` (result or error). There is no exception mechanism and no "throw a value"
statement — see [Panics](#panics-paparika) below for why `paparika` is not that either.

## Chaguo\<T\> (Option)

`Chaguo<T>` is either a value (`Kuna(T)`) or `Hamna` (nothing).

```asili
weka val = m.pata("ufunguo")    # returns Chaguo<T>
weka hakuna = Hamna             # explicit `: Chaguo<Namba>` annotation on a bare Hamna
                                 # currently fails to type-check (SEM010) — omit it
```

### Unwrapping Safely

```asili
# .angu(default) unwraps or returns default
weka idadi = m.pata("idadi").angu(0)

# Pattern match
linganisha val {
  Hamna => { chapisha("Hakuna") }
  _     => { chapisha("Inapatikana") }
}
```

| Njia | Matokeo | Maelezo |
|---|---|---|
| `c.angu(mbadala)` | `T` | Unwrap or return `mbadala` if `Hamna` |
| `c.ni_po()` | `Ukweli` | `kweli` if has a value |
| `c.ni_tupu()` | `Ukweli` | `kweli` if `Hamna` |
| `c.hakikisha(ujumbe)` | `T` | Unwrap or panic with `ujumbe` if `Hamna` |

### Propagating with `?`

The `?` operator propagates `Hamna` (or an error) upward out of the current function:

```asili
weka a = orodha(5, 10, 15)
weka kipengee = a[1]?     # 10, or propagates if out of bounds
```

## Tokeo\<T,E\> (Result)

`Tokeo<T,E>` is either `Sawa(value)` (Ok) or `Kosa(error)` (Err). Used for operations that may
fail. Built via the prelude constructors `tokeo(v)` (alias `ok(v)`) and `kosa(e)`.

### The Consume-in-Scope Rule

A `Tokeo` binding **must be consumed** — via `linganisha` or `?`/`jaribu` — in the same scope
it was created in; the checker rejects an assigned-but-unused `Tokeo` (`SEM048`). Calling a
`Tokeo` method (`.ni_kosa()`, `.angu()`, etc.) later, on a value already stored in a variable,
does **not** count as consuming it — only `linganisha`/`?`/`jaribu` satisfy the checker.

```asili
# Built-in gawio returns Tokeo<Namba, Neno>
linganisha gawio(10, 0) {
  Tokeo::Sawa(v)  => { chapisha("jibu: " + (v kama Neno)) }
  Tokeo::Kosa(e) => { chapisha("kushindwa: " + e) }   # "Haiwezekani kugawanya na sifuri"
}
weka jibu2 = jaribu gawio(10, 2)   # 5.0 — jaribu unwraps or propagates
```

### jaribu — Unwrap or Propagate

`jaribu` unwraps a `Tokeo` or propagates the error to the caller:

```asili
weka matokeo = jaribu gawio(10, 2)    # 5.0
# ikiwa gawio ingerudisha Kosa, jaribu ingepeleka kosa hadi kazi inayoita
```

### Full Example

Match `Tokeo::Sawa(v)`/`Tokeo::Kosa(e)` directly — this works against a `Tokeo` returned by any
function, built-in or user-defined, and binds the wrapped value/error:

```asili
leta matumizi
leta hisabati

kazi gawanya(a: Namba, b: Namba) -> Tokeo<Namba, Neno> {
  ikiwa b == 0 {
    rejesha kosa("Haiwezekani kugawanya na sifuri")
  }
  rejesha tokeo(a / b)
}

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
  linganisha gawanya(10, 2) {
    Tokeo::Sawa(v)  => { chapisha("Jibu: " + (v kama Neno)) }
    Tokeo::Kosa(e) => { chapisha("Kosa: " + e) }
  }
  linganisha gawanya(10, 0) {
    Tokeo::Sawa(v)  => { chapisha("Jibu: " + (v kama Neno)) }
    Tokeo::Kosa(e) => { chapisha("Kosa: " + e) }
  }
}
```

Method-based checks (`.ni_kosa()`, `.kosa()`) also work, but only against the value where it's
first produced — calling them later on a value stored in a `weka` doesn't satisfy `SEM048`:

```asili
ikiwa gawanya(10, 0).ni_kosa() {
  chapisha("Kosa lilitokea")
}
```

### Tokeo Methods

| Njia | Matokeo | Maelezo |
|---|---|---|
| `t.angu(mbadala)` | `T` | Unwrap the Ok value or return `mbadala` on error |
| `t.ni_sawa()` | `Ukweli` | `kweli` if Ok |
| `t.ni_kosa()` | `Ukweli` | `kweli` if Err |
| `t.kosa()` | `E` | Get the error value (panics if called on Ok) |

## Early Error Return

There is no "throw a value" statement — `tupa <jina>` only drops a variable from scope (see
[Language Basics](Language-Basics#tupa-drop-is-not-error-throwing)). To exit early with an
error, return `Tokeo`'s `Kosa` variant:

```asili
kazi hakikisha_umri(umri: Namba) -> Tokeo<Namba, Neno> {
  ikiwa umri < 0 {
    rejesha kosa("Umri hauwezi kuwa hasi")
  }
  ikiwa umri > 150 {
    rejesha kosa("Umri si wa kawaida")
  }
  rejesha tokeo(umri)
}
```

## Choosing Between Chaguo and Tokeo

| Hali | Mbinu |
|---|---|
| Thamani inaweza kukosekana | `Chaguo<T>`, angalia na `Hamna` |
| Operesheni inaweza kushindwa | `Tokeo<T,E>`, tumia `jaribu` |
| Unataka kusimamisha mara moja | `rejesha kosa(...)` kutoka kazi inayorudisha `Tokeo` |
| Index inaweza kuwa nje ya mipaka | `a[i]?` kueneza makosa |

## Design Rationale: Why `jaribu` and `?` Both Exist

`docs/spec/08-resolved-decisions.md` section 9.8 records the actual resolved design for error
propagation — worth knowing because it explains *why* the language ended up with two spellings
for the same operation rather than picking just one:

| Topic | Decision |
|---|---|
| `jaribu` | Block or construct for error propagation. |
| `?` operator | Unwraps `SAWA(thamani)` or returns the `KOSA` variant to the caller. Used with `Tokeo<T, E>`. |

The spec explicitly left the *exact* syntax open at the design stage — "Exact syntax (e.g.
`jaribu { ... }` or `?` suffix) is fixed at implementation time" — rather than committing to one
form up front. What actually shipped is **both**, serving two different shapes of call site:

- **`jaribu <expr>`** (prefix keyword) reads naturally in Swahili as "try this expression," and
  is the form used when unwrapping a whole function call: `jaribu gawio(10, 2)`.
- **`?`** (postfix operator) is reserved for **indexing specifically** — `a[i]?` — where a
  prefix keyword would read awkwardly ahead of an already-postfix `[...]` access.

Both compile to the same underlying propagation behavior: unwrap the `Sawa`/`Kuna` case, or
return the `Kosa`/`Hamna` case immediately to the caller. Neither can be used outside a function
whose own return type is compatible with the value being propagated (a `Tokeo`-returning
function to propagate a `Tokeo`, etc.) — the type checker enforces that the propagated error
type lines up with the enclosing function's declared return type.

## Panics (`paparika`)

Panics are **not** part of the recoverable-error story. Per `docs/spec/05-standard-library.md`'s
error model:

> Panic (`paparika`) is reserved for unrecoverable critical conditions (for example, internal
> invariants or undefined behaviour detected inside `wazi` blocks). Recoverable errors in the
> standard library must be expressed via `Tokeo<T, E>` and resolved using `linganisha` or
> `jaribu`, not via panic.

Concretely, in the implementation today, panics show up for **programming errors**, not data
errors — e.g. calling `.fungua()` on a `Fungo` (mutex) without a matching prior `.funga()`, or
`a.ingiza(i, v)` with `i` out of bounds (`a[10] = 1` on a shorter list panics rather than
growing it). `docs/spec/03-syntax.md` is explicit that **panics cannot be caught in Asili** —
there is no panic-catching construct analogous to `try`/`catch` in other languages. If a
condition is something a caller could reasonably recover from (division by zero, a missing
dictionary key, an out-of-bounds read via `a[i]?`), it is modeled as `Tokeo`/`Chaguo`, not a
panic.
