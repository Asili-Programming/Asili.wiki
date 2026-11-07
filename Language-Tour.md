Normative source: [docs/language/](https://github.com/Asili-Programming/Asili/tree/main/docs/language) and [docs/spec/](https://github.com/Asili-Programming/Asili/tree/main/docs/spec)

# Language Tour

Asili's syntax vocabulary is Swahili; its semantics map onto familiar systems-language
concepts (functions, structs, traits, ownership, `Result`/`Option`). This page is the index
for the language section of the wiki — a full keyword cheat-sheet, then links to the four
pages that go deep on each area.

## Hello World

```asili
leta matumizi

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
  chapisha("Habari Dunia!")
}
```

Every runnable program has a `kuu` entry point taking `hoja: Orodha<Neno>` (CLI args) and
returning `Tupu` (void). `leta matumizi` imports the I/O module that provides `chapisha`
(print).

## Keyword Cheat-Sheet

Swahili keyword → English meaning, pulled from actual usage across `docs/language/*.md`.

| Swahili | English | Purpose / example |
|---|---|---|
| `weka` | let (mutable) | `weka jina = "Amara"` — declares a reassignable variable |
| `thabiti` | const (immutable) | `thabiti PI = 3.14159` — cannot be reassigned |
| `kazi` | function | `kazi salamu(jina: Neno) -> Neno { ... }` |
| `rejesha` | return | `rejesha "Habari, " + jina` |
| `kuu` | main (entry point) | `kazi kuu(hoja: Orodha<Neno>) -> Tupu { ... }` |
| `ikiwa` | if | `ikiwa alama >= 90 { ... }` |
| `au_ikiwa` | else if | `au_ikiwa alama >= 60 { ... }` |
| `vinginevyo` | else | `vinginevyo { ... }` |
| `linganisha` | match | `linganisha n { 0 => {...} _ => {...} }` |
| `kwa` ... `katika` | for-in (iterate collection) | `kwa x katika orodha(1,2,3) { ... }` |
| `kwa` ... `kutoka` ... `hadi` | for (numeric range) | `kwa i kutoka 0 hadi 5 { ... }` |
| `wakati` | while | `wakati i < 5 { ... }` |
| `wakati milele` | infinite loop | `wakati milele { ... vunja }` |
| `vunja` | break | `ikiwa n >= 3 { vunja }` |
| `endelea` | continue | `ikiwa i % 2 != 0 { endelea }` |
| `lebo` | label (for nested-loop break) | `lebo 'nje: wakati milele { ... vunja 'nje }` |
| `tupa` | explicit drop | `tupa x` — removes `x` from scope early (not error-throwing) |
| `umbo` | struct | `umbo Mtu { jina: Neno, umri: Namba }` |
| `shughuli ya` | impl (methods) | `shughuli ya Mtu { kazi salamu(self: Mtu) -> Neno {...} }` |
| `shughuli ya X kwa Y` | impl Trait for Type | `shughuli ya Paka kwa Inayoonyeshwa { ... }` |
| `sifa` | trait | `sifa Inayoonyeshwa { kazi onyesha(self: Self) -> Neno }` |
| `jenum` | enum | `jenum Rangi { Nyekundu, Kijani, Bluu }` |
| `leta` | import | `leta matumizi`, `leta hisabati::{jumla, gawio}` |
| `umma` | public (export) | `umma kazi salamu(...) -> Neno { ... }` |
| `jaribu` | try / unwrap-or-propagate | `weka v = jaribu gawio(10, 2)` |
| `?` | error-propagation operator (postfix) | `a[i]?` |
| `kama` | as (type cast) | `n kama Neno`, `200 kama Biti8` |
| `azima` | immutable borrow | `weka r = azima x` |
| `azima_tenda` | mutable borrow | `azima_tenda x` |
| `paparika` | panic (unrecoverable abort) | reserved for internal-invariant failures |
| `na` | logical AND | `kweli na kweli` |
| `au` | logical OR | `kweli au si_kweli` |
| `siyo` | logical NOT | `siyo kweli` → `si_kweli` |
| `na_biti` / `au_biti` / `xor_biti` / `siyo_biti` | bitwise AND/OR/XOR/NOT | `12 na_biti 10` → `8` |
| `sogeza_kushoto` / `sogeza_kulia` | bit shift left/right | `1 sogeza_kushoto 4` → `16` |
| `kweli` / `si_kweli` | boolean true/false | `weka hai: Ukweli = kweli` |
| `Hamna` | the "no value" case of `Chaguo<T>` | `linganisha val { Hamna => {...} _ => {...} }` |
| `wazi` | unsafe block (systems/hardware access) | fixed-width types, raw pointers |
| `tenda` | spawn (1:1 OS thread) | `tenda("mfanyakazi", tx, 5)` (via `leta sambamba`) |

## Where to go next

- **[Language Basics](Language-Basics)** — variable declaration and mutability rules, primitive
  types, the full operator precedence table, control flow (`ikiwa`/`linganisha`/loops), and
  function definitions.
- **[Data Structures](Data-Structures)** — `Orodha<T>`, `Kamusi<K,V>`, `Seti<T>`, `Jozi`
  (tuples), `umbo` (structs) with `shughuli ya` methods, and `jenum` (enums).
- **[Type System](Type-System)** — the three numeric tiers (`Namba`, fixed-width `Biti*`,
  arbitrary-precision `Namba_Kuu`/`Namba_Sahihi`), nullability (`Chaguo<T>`/`T?`), casting
  rules, `sifa` (traits) and generics, and a type-level look at ownership/borrowing.
- **[Error Handling](Error-Handling)** — `Chaguo<T>` vs `Tokeo<T,E>`, the `?` operator and
  `jaribu` keyword for propagation, and how panics (`paparika`) differ from recoverable errors.
