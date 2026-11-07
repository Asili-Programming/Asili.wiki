Normative source: [docs/language/07-mfumo-wa-aina.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/07-mfumo-wa-aina.md), [docs/language/08-njia-za-aina.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/08-njia-za-aina.md), and [docs/spec/04-type-system.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/04-type-system.md)

# Type System

Part of the [Language Tour](Language-Tour). See also [Language Basics](Language-Basics),
[Data Structures](Data-Structures), [Error Handling](Error-Handling). Full memory-model detail
(value representation, GC design) belongs on the Architecture pages — this page covers only the
type-level view of ownership.

## Numeric Types: Three Tiers

`docs/spec/04-type-system.md` groups numeric types into three tiers by intent:

### Tier 1 — Safu ya Urahisi (ease / default)

| Swahili | Technical | Description |
|---|---|---|
| `Namba` | `f64` | Default number. Handles integers and decimals automatically. |

An integer literal like `2026` has type `Namba` (`f64`) unless context requires a different
numeric type.

### Tier 2 — Safu ya Nguvu (systems / fixed-precision)

Used inside `wazi` blocks or when performance/memory is critical; these map directly to
hardware registers.

| Swahili | Technical |
|---|---|
| `Biti8`, `uBiti8` | `i8`, `u8` |
| `Biti16`, `uBiti16` | `i16`, `u16` |
| `Biti32`, `uBiti32` | `i32`, `u32` |
| `Biti64`, `uBiti64` | `i64`, `u64` |

For `Biti*`/`uBiti*` core operators, overflow/underflow uses deterministic two's-complement
wrapping. Checked behavior (explicit `Mfuriko`/overflow and `Ufinyu`/underflow friction terms)
is available through APIs that return `Tokeo`.

### Tier 3 — Safu ya Ukubwa (scale / arbitrary precision)

| Swahili | Technical | Notes |
|---|---|---|
| `Namba_Kuu` | BigInt (`num-bigint`) | No literal syntax — construct via `namba_kuu_kutoka(neno)` (`Tokeo<Namba_Kuu, Neno>`, requires `leta hisabati`), or infallibly via `namba kama Namba_Kuu` (truncates toward zero). The reverse cast (`kama Namba`) is fallible: `Chaguo<Namba>`. |
| `Namba_Sahihi` | BigDecimal (`bigdecimal`) | Same construction story: `namba_sahihi_kutoka(neno)`, or infallible `kama Namba_Sahihi` from `Namba`; `kama Namba` back is fallible. Arithmetic is **exact decimal**, not `f64`. |

```asili
leta hisabati

weka kubwa = jaribu (namba_kuu_kutoka("999999999999999999999999999999999999999999999999"))
weka moja = jaribu (namba_kuu_kutoka("1"))
chapisha((kubwa + moja) kama Neno)   # exact, not rounded by f64

weka a = jaribu (namba_sahihi_kutoka("0.1"))
weka b = jaribu (namba_sahihi_kutoka("0.2"))
chapisha((a + b) kama Neno)          # "0.3" exactly -- unlike plain Namba 0.1 + 0.2
```

Compare to plain `Namba`, which shows the ordinary `f64` rounding problem:

```asili
chapisha((0.1 + 0.2) kama Neno)   # "0.30000000000000004" — f64 rounding
```

**Mixed arithmetic widens automatically:** a `Namba` operand widens to match a `Namba_Kuu` or
`Namba_Sahihi` operand on the other side; `Namba_Kuu` mixed with `Namba_Sahihi` promotes to
`Namba_Sahihi`. Two `Namba_Kuu` operands (or `Namba_Kuu` mixed only with `Namba`) stay in exact
integer arithmetic — division is exact/truncating, not decimal:

```asili
leta hisabati

weka a = jaribu (namba_kuu_kutoka("100"))
weka b = jaribu (namba_kuu_kutoka("3"))
chapisha((a / b) kama Neno)   # "33", not "33.333..."
```

## Other Primitives

| Swahili | Technical | Notes |
|---|---|---|
| `Ukweli` | `bool` | `kweli` / `si_kweli` |
| `Herufi` | `char` | Single Unicode scalar |
| `Tupu` | `()` | Unit/void type |
| `Neno` | `String` (UTF-8, heap) | String methods (`urefu`, `gawanya`, `badilisha`, etc.) are cataloged in `docs/language/08-njia-za-aina.md`; see [Data Structures](Data-Structures) for the collection types. |

`Neno` distinguishes grapheme-based length from byte length — relevant when reasoning about
type-level string behavior:

```asili
weka s = "café"
s.urefu()          # 4  (c, a, f, é — four graphemes)
s.biti_ngapi()     # 5  (é is two bytes in UTF-8)
```

Common string convenience methods avoid repetitive search and counting loops:

```asili
weka s = "ha ha"
s.tupu()             # si_kweli
s.ina("ha")          # kweli
s.hesabu("ha")       # 2
"x".rudia(3)         # "xxx"
```

`hesabu` counts non-overlapping occurrences and returns `0` for an empty search string.

## Special Floating-Point Values

`Namba` follows IEEE 754 semantics — these are valid `Namba` states, not error states:

| Jina | Aina | Thamani | Maelezo |
|---|---|---|---|
| `Ukomo` (alias `INF`) | `Namba` | `∞` | Positive infinity |
| `-Ukomo` | `Namba` | `-∞` | Negative infinity |
| `Siyo_Namba` (alias `NAN`) | `Namba` | `NaN` | Not a Number |

```asili
leta hisabati

1 / 0        # Ukomo
-1 / 0       # -Ukomo
0 / 0        # Siyo_Namba

ni_ukomo(Ukomo)             # kweli
si_namba(Siyo_Namba)        # kweli
ni_namba(42)                # kweli
Siyo_Namba == Siyo_Namba    # si_kweli  (NaN is never equal to itself)
```

## Nullability

`Chaguo<T>` is a formal type with two variants: `Kuna(T)` and `Hamna`. `T?` is pure syntactic
sugar for `Chaguo<T>` — one type, two spellings — and `Hamna` is the value for the empty case.

```asili
weka val = m.pata("ufunguo")    # returns Chaguo<T>
```

**Known gap:** an explicit `: Chaguo<Namba>` annotation on a bare `Hamna` currently fails to
type-check (`SEM010`) — omit the annotation and let inference carry it.

Full `Chaguo`/`Tokeo` behavior (unwrapping, matching, propagation) is covered on
[Error Handling](Error-Handling).

## Casting (kama)

- **Promotion:** e.g. `Biti32` → `Namba` is automatic where safe.
- **Demotion:** e.g. `Namba` → `Biti32` requires an explicit cast and may fail.
- **Explicit cast keyword:** `kama` — e.g. `weka x = namba_kuu kama Biti64`.
- **Precedence:** `kama` binds tighter than arithmetic — `a + b kama Namba` means
  `a + (b kama Namba)`.
- **Failure:** when a cast can fail (e.g. `1000 kama Biti8`), the result type becomes `T?`
  (i.e. `Chaguo<T>`) and the value is `Hamna` on failure — the caller must handle nullability
  explicitly rather than getting a runtime crash.

```asili
weka b8 = 1000 kama Biti8   # Chaguo(Hamna) — 1000 overflows Biti8; don't jaribu here if you
                             # want to inspect the failure, jaribu panics on Hamna
```

Conversion **to** `Neno` (`x kama Neno`) is defined via the `Onyesheka` (Display) trait;
standard types implement it by default. Note this is a real gap to watch for: casting a
`Chaguo<T>` or `Tokeo<T,E>` itself to `Neno` does **not** unwrap it — it produces a debug-format
string (e.g. `Chaguo(Kuna(Namba(42.0)))`), not the inner value. Always unwrap first with
`.angu(default)`, `linganisha`, or `jaribu`.

## Sifa (Traits) and Generics

Declare a trait (interface) with `sifa` — signatures only, no bodies:

```asili
sifa Inayoonyeshwa {
  kazi onyesha(self: Self) -> Neno
}
```

Implement it for a struct with `shughuli ya X kwa Trait` (or the equivalent colon form,
`shughuli ya X: Trait`):

```asili
umbo Paka { jina: Neno }

shughuli ya Paka kwa Inayoonyeshwa {
  kazi onyesha(self: Paka) -> Neno {
    rejesha "Paka(" + self.jina + ")"
  }
}
```

The compiler checks every required method is present with a matching signature (`Self`
resolves to the implementing type) — a gap is diagnostic `SEM105`, raised at compile time, not
runtime:

```
[semantiki:SEM105] njia 'jina_fupi' ya sifa 'Inayoonyeshwa' haijatekelezwa kwa 'Paka'
```

**Trait objects / dynamic dispatch are not implemented** — there is no way to write "any value
implementing trait X" as a generic parameter or function-argument type (no `dyn`-equivalent).
A trait's only role today is (1) this completeness check and (2) disambiguating which `shughuli
ya` block a method call resolves through.

### Generic Structs and Enums

Structs and enums can be parameterized over a type:

```asili
umbo Sanduku<T> {
  thamani: T
}

jenum Matokeo<T, E> {
  Sawa(T),
  Kosa(E),
}
```

The type parameter is available in field and variant types — this is literally how the
built-in `Tokeo<T,E>` and `Chaguo<T>` are shaped.

## Visibility and Module-Level Constants

By default, functions, structs, and enums are private to their file. `umma` exports them:

```asili
umma kazi salamu(jina: Neno) -> Neno {
  rejesha "Habari, " + jina
}

umma umbo Mtu {
  jina: Neno
  umri: Namba
}

umma jenum Rangi { Nyekundu, Kijani, Bluu }
```

Module-level constants are evaluated at load time and available everywhere in the file:

```asili
thabiti PI: Namba = 3.14159265358979
thabiti TOLEO: Namba = 1
```

## Ownership and References (type-level view)

Asili's default memory model is **ownership and borrowing**: every value has a single owner;
assignment and argument passing **move** ownership by default unless the type implements the
`Nakala` (Copy) trait.

| Swahili | Technical | Notes |
|---|---|---|
| `Rejeo` | `&T` | Immutable borrow, produced by `azima` |
| `Rejeo_Tenda` | `&mut T` | Mutable borrow, produced by `azima_tenda` |
| `Muda_wa_Kuishi` | Lifetimes | How long a reference stays valid (inferred by default) |

```asili
weka x = 42
weka r = azima x          # immutable reference
```

**Aliasing rule:** many immutable borrows, or a single mutable borrow, are allowed for the same
binding at once — never both simultaneously. This is enforced at **compile time** by the
semantic analyzer (`Binding` tracking in `core/parser/src/semantic/analyzer.rs`), not just
parsed and ignored:

```asili
# taking both azima x and azima_tenda x for the same x in the same scope raises:
# SEM043: migongano ya borrowing kwa: x
```

**Drop:** `tupa varname` explicitly drops a variable from scope early (when followed by an
identifier, not parentheses):

```asili
weka faili = soma_faili("data.txt")
# ... use faili ...
tupa faili    # explicitly released
```

**Implementation note:** the move/borrow checker itself is real and enforced at compile time
today. What's still missing is *runtime* backing for moves — the evaluator currently clones
regardless of a move having "happened" at the type level. Types needing shared mutation should
reach for `Kasha_GC<T>` (opt-in, reference-counted, via `leta kasha_gc`) rather than relying on
aliasing semantics; see [Data Structures](Data-Structures#other-built-in-wrappers) for its
method table.
