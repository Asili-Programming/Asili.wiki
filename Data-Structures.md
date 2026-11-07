Normative source: [docs/language/04-muundo-data.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/04-muundo-data.md), [docs/language/08-njia-za-aina.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/08-njia-za-aina.md), and [docs/design/data-shapes-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/data-shapes-design.md)

# Data Structures

Part of the [Language Tour](Language-Tour). See also [Language Basics](Language-Basics),
[Type System](Type-System), [Error Handling](Error-Handling).

## Orodha\<T\> (List)

A dynamic, ordered, zero-indexed collection.

### Creation

```asili
weka tupu = orodha()                  # empty list
weka namba = orodha(10, 20, 30)       # list of three numbers
weka maneno = orodha("a", "b", "c")   # list of strings
weka mseto = [1, 2, 3]                # list literal syntax
```

### Methods

| Usemi | Matokeo | Maelezo |
|---|---|---|
| `a.urefu()` | `Namba` | Number of elements |
| `a.clona()` | `Orodha<T>` | Deep copy of the list |
| `a.ongeza(x)` | `Tupu` | Append `x` to end (mutates in place) |
| `a.ondoa(i)` | `Chaguo<T>` | Remove and return element at index `i`; `Hamna` if out of bounds |
| `a.kila_mmoja(f)` | `Tupu` | Call function `f` (a **string literal** naming it) for each element; no-op if no argument |
| `a.ingiza(i, v)` | `Tupu` | Replace element at index `i` with `v` (mutates in place); panics if `i` out of bounds — does **not** grow the list. `a[i] = v` desugars to this. |
| `a[i]?` | `T` | Index with error propagation (not a method) |

```asili
weka a = orodha(5, 10, 15)
chapisha(a.urefu() kama Neno)    # 3
chapisha(a[0]? kama Neno)        # 5
chapisha(a[2]? kama Neno)        # 15

a.ongeza(20)
chapisha(a.urefu() kama Neno)    # 4

weka kipengee = a.ondoa(1)       # removes 10, returns Chaguo(10)
```

Indexing and index-assignment:

```asili
weka a = orodha(5, 10, 15)
weka x = a[0]?    # 5   — propagates if out of bounds

a[1] = 99         # a is now [5, 99, 15]
a[10] = 1         # panics: "ingiza: index nje ya mipaka" — does not grow the list;
                  # use .ongeza(x) to append instead
```

`kila_mmoja` takes the callback's **name as a string**, not a bare identifier:

```asili
kazi chapisha_kitu(x: Namba) -> Tupu {
  chapisha(x kama Neno)
}
a.kila_mmoja("chapisha_kitu")
```

Iterating:

```asili
weka jumla = 0
kwa x katika orodha(1, 2, 3, 4, 5) {
  jumla = jumla + x
}
chapisha(jumla kama Neno)   # 15
```

---

## Kamusi\<K,V\> (Dictionary / Map)

A key-value store. Keys can be any hashable type.

### Creation

```asili
weka m = kamusi_tupu()              # empty dictionary
weka m2 = {"jina": "Amara", "mji": "Nairobi"}   # literal syntax
```

**Note:** `{...}` map literals (like `[...]` list literals) require all values to share one
type — `{"jina": "Amara", "umri": 30}` mixes `Neno` and `Namba` values and fails to compile
(`SEM100`). Use `kamusi_tupu()` + `.ingiza(...)` to build a dict with mixed value types.

### Methods

| Usemi | Matokeo | Maelezo |
|---|---|---|
| `m.ingiza(k, v)` | `Tupu` | Insert or update key `k` with value `v` |
| `m.weka_key(k, v)` | `Tupu` | Alias for `ingiza` |
| `m.pata(k)` | `Chaguo<V>` | Get value for key; `Hamna` if missing |
| `m.vipo(k)` | `Ukweli` | `kweli` if key exists |
| `m.funguo()` | `Orodha` | All keys as a list |
| `m.idadi()` | `Namba` | Number of entries |
| `m.clona()` | `Kamusi<K,V>` | Deep copy |

```asili
weka m = kamusi_tupu()
m.ingiza("mji", "Nairobi")
m.ingiza("idadi", 5000000)

weka mji = m.pata("mji").angu("")           # "Nairobi" — kama Neno does NOT unwrap
                                             # a Chaguo<Neno>; use .angu() instead
weka idadi = m.pata("idadi").angu(0)        # 5000000
weka nchi = m.pata("nchi").angu("Haijulikani")  # "Haijulikani"
```

**Two different read forms, not interchangeable:**

```asili
m["toleo"] = 2                 # insert/update via index syntax

m["jina"]                      # "Amara" — plain value (or bare Hamna if missing)
m.pata("jina")                 # Chaguo(Kuna(Neno("Amara"))) — wrapped in Chaguo
```

`m[k]` (direct index-read) returns the plain value, or bare `Hamna` if the key is missing — it
does **not** wrap the result in `Chaguo` the way `m.pata(k)` does.

---

## Jozi (Pair / Tuple)

An immutable pair of two values, which can be different types.

### Creation and Access

```asili
weka p = jozi(3, "nchi")
weka kuratibu = jozi(10.5, -4.2)

weka kwanza = p.kwanza()    # 3
weka pili = p.pili()        # "nchi"
```

Destructuring binds both values directly:

```asili
weka (jina, umri) = p
```

| Njia | Matokeo | Maelezo |
|---|---|---|
| `p.kwanza()` | `A` | First element of the pair |
| `p.pili()` | `B` | Second element of the pair |
| `p.clona()` | `Jozi<A,B>` | Deep copy |

Nested pairs:

```asili
weka nested = jozi(jozi(1, 2), "tatu")
weka ndani = nested.kwanza()
weka a = ndani.kwanza() kama Namba    # 1
weka b = ndani.pili() kama Namba      # 2
```

Tuples also destructure in `linganisha`:

```asili
weka p = jozi(10, "moja")

linganisha p {
  (0, _)    => { chapisha("sifuri kwanza") }
  (n, neno) => { chapisha((n kama Neno) + " ni " + (neno kama Neno)) }
  _ => {}   # exhaustiveness checker requires this even though the two arms above cover p
}
```

---

## Seti\<T\> (Set)

A collection of unique values (duplicates ignored). Always in scope via `msingi` — no `leta`
required, matching `Kumbukumbu<T>`'s always-on treatment rather than `Kasha_GC<T>`'s opt-in one.

### Creation

```asili
weka s = seti(1, 2, 3, 2, 1)   # duplicates ignored: length 3
weka tupu2 = seti_tupu()
```

### Methods

```asili
weka s = seti_tupu()
s.ongeza(1)                # add member
weka ipo = s.ina(1)         # Ukweli: kweli
weka ilitolewa = s.ondoa(1) # Ukweli: kweli if it was present
weka idadi_w = s.urefu()    # Namba
weka orodha_w = s.orodha()  # convert to Orodha<T>
weka nakala = s.clona()
```

| Njia | Maelezo |
|---|---|
| `s.ongeza(v)` | Add a member (no-op if already present) |
| `s.ondoa(v)` | Remove; returns `Ukweli` — true if it was present |
| `s.ina(v)` | `Ukweli`: is `v` a member? |
| `s.urefu()` | Member count |
| `s.orodha()` | Convert to `Orodha<T>` |
| `s.clona()` | Clone |

**Iteration order is unspecified** — `Seti` is backed by Rust's `HashSet` internally, so
`.orodha()` does not guarantee the same order across versions or even across runs.

---

## Umbo (Struct)

A user-defined record type with named fields.

### Definition and Instantiation

```asili
umbo Mtu {
  jina: Neno
  umri: Namba
  hai: Ukweli
}

weka m = Mtu { jina: "Baraka", umri: 30, hai: kweli }
```

### Field Access

```asili
chapisha(m.jina)             # Baraka
chapisha(m.umri kama Neno)   # 30
```

### Structs Are Not Mutated In Place

Rebuild a new value instead:

```asili
weka m2 = Mtu { jina: m.jina, umri: m.umri + 1, hai: m.hai }
```

(The REPL docs show field assignment, `p.x = 10.0`, working at the top level for a bare local —
but the tutorial's own pattern for producing an "updated" struct is rebuilding via a new struct
literal, which is the idiomatic form to reach for.)

### Methods via shughuli ya

The method's first parameter must be named `self`, typed with the struct it belongs to:

```asili
shughuli ya Mtu {
  kazi salamu(self: Mtu) -> Neno {
    rejesha "Habari, " + self.jina
  }
}

weka m = Mtu { jina: "Zawadi", umri: 25, hai: kweli }
chapisha(m.salamu())    # Habari, Zawadi
```

### Struct Destructuring in linganisha

```asili
umbo Pika { x: Namba, y: Namba }
weka p = Pika { x: 3, y: 4 }

linganisha p {
  Pika { x: 0, y: _ } => { chapisha("kwenye mstari wa y") }
  Pika { x: a, y: b } => { chapisha("(" + (a kama Neno) + ", " + (b kama Neno) + ")") }
  _ => {}   # exhaustiveness checker requires this even though the two arms above cover p
}
```

### Implementing a Trait for a Struct

```asili
sifa Inayoonyeshwa {
  kazi onyesha(self: Self) -> Neno
}

umbo Paka { jina: Neno }

shughuli ya Paka kwa Inayoonyeshwa {
  kazi onyesha(self: Paka) -> Neno {
    rejesha "Paka(" + self.jina + ")"
  }
}
```

Two equivalent syntaxes for attaching a trait impl: `shughuli ya Paka kwa Inayoonyeshwa { ... }`
(the `kwa` keyword form) or `shughuli ya Paka: Inayoonyeshwa { ... }` (colon form). See
[Type System](Type-System) for the full `sifa` (trait) model, including the completeness check
(`SEM105`) that runs at compile time.

---

## Jenum (Enums)

Named variants with optional data.

```asili
jenum Rangi {
  Nyekundu
  Kijani
  Bluu
}

weka r = Rangi::Nyekundu

linganisha r {
  Rangi::Nyekundu => { chapisha("Moto") }
  Rangi::Kijani   => { chapisha("Asili") }
  Rangi::Bluu     => { chapisha("Baridi") }
  _               => { chapisha("Nyingine") }
}
```

Enums can carry data per variant, and can be generic — this is how the built-in `Tokeo<T,E>`
and `Chaguo<T>` themselves are shaped:

```asili
jenum Matokeo<T, E> {
  Sawa(T),
  Kosa(E),
}
```

Destructuring an enum in `linganisha` binds the wrapped value:

```asili
jenum Jibu { Sawa(Namba), Kosa(Neno) }

weka j = Jibu::Sawa(42)

linganisha j {
  Jibu::Sawa(n) => { chapisha("Jibu: " + (n kama Neno)) }
  Jibu::Kosa(e) => { chapisha("Kosa: " + e) }
  _             => {}
}
```

> **Naming note:** the keyword that actually defines an enum is `jenum` (as used consistently
> throughout `docs/language/`). Some spec-level documents (`docs/SPECIFICATION.md`,
> `docs/spec/07-execution-and-roadmap.md`) refer to the concept generically as `Jumla<T>`
> ("sum type") in a features table, but no such keyword or type name exists in the parser or
> examples — `jenum` plus a type name (e.g. `jenum Rangi { ... }`, matched with `Rangi::Variant`)
> is the real, implemented syntax.

---

## Other Built-in Wrappers

Two more container-shaped types are always available; they matter mostly for the ownership
model, covered in more depth on [Type System](Type-System):

- **`Kumbukumbu<T>`** (heap box) — `kumbukumbu_unda(v)` / `.pata()` (returns a clone). No
  `.weka()` — it does not support shared mutation.
- **`Kasha_GC<T>`** (opt-in reference-counted shared cell, via `leta kasha_gc`) —
  `kasha_gc_unda(v)`, `.pata()`, `.weka(v)`, `.shirikisha()` (explicit share, like Rust's
  `Rc::clone`), `.idadi()` (live handle count). `==` compares cell identity, not contents.
