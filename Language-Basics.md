Normative source: [docs/language/01-misingi.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/01-misingi.md), [docs/language/02-kazi.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/02-kazi.md), [docs/language/03-udhibiti.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/03-udhibiti.md), [docs/language/09-waendeshaji.md](https://github.com/Asili-Programming/Asili/blob/main/docs/language/09-waendeshaji.md), and [docs/spec/03-syntax.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/03-syntax.md)

# Language Basics

Part of the [Language Tour](Language-Tour). See also [Data Structures](Data-Structures),
[Type System](Type-System), [Error Handling](Error-Handling).

## Comments

```asili
# Hii ni maoni ya mstari mmoja
// Hii pia ni maoni
```

Both `#` and `//` start a line comment.

## Variable Declaration

```asili
weka jina = "Amara"       # mutable variable
thabiti kasi = 3.0        # immutable constant
```

- `weka` declares a **mutable** variable — reassignment is allowed.
- `thabiti` declares an **immutable** constant — reassignment is a compile error.
- Variables must be declared with `weka` or `thabiti` before use.

```asili
weka alama = 0
alama = alama + 10        # ok
thabiti PI = 3.14159
# PI = 3.0               # error: thabiti haiwezi kubadilishwa
```

Explicit type annotations use `name: Type`:

```asili
weka umri: Namba = 25
weka nchi: Neno = "Kenya"
weka hai: Ukweli = kweli
```

## Primitive Types (quick view)

| Aina | Maelezo | Mfano |
|---|---|---|
| `Namba` | Floating-point number | `3.14`, `100`, `-7.5` |
| `Neno` | UTF-8 string | `"Habari"`, `""` |
| `Ukweli` | Boolean | `kweli`, `si_kweli` |
| `Herufi` | Single Unicode character | `'a'`, `'ñ'` |
| `Tupu` | No value (unit type) | — |

Full numeric-tier breakdown (`Biti8`...`uBiti64`, `Namba_Kuu`, `Namba_Sahihi`), nullability, and
casting rules live on the [Type System](Type-System) page. One cast used constantly in basic
code: `kama`.

```asili
weka n: Namba = 65
weka h = n kama Herufi      # 'A'
weka s = n kama Neno        # "65"
weka u = n kama Ukweli      # kweli (nonzero)

weka b: Biti8 = jaribu (200 kama Biti8)   # may fail: Chaguo<Biti8>
```

## Operators

Ground truth for precedence is the parser's precedence-climbing chain in
`core/parser/src/parse.rs`. Full table, loosest-first:

| Kiwango | Waendeshaji | Ushirikiano |
|---|---|---|
| 1 (chini/loosest) | `au` | Left→Right |
| 2 | `na` | Left→Right |
| 3 | `au_biti` | Left→Right |
| 4 | `xor_biti` | Left→Right |
| 5 | `na_biti` | Left→Right |
| 6 | `==`, `!=` | Left→Right |
| 7 | `<`, `>`, `<=`, `>=` | Left→Right |
| 8 | `sogeza_kushoto`, `sogeza_kulia` | Left→Right |
| 9 | `+`, `-` | Left→Right |
| 10 | `*`, `/`, `%` | Left→Right |
| 11 | `**` | Right→Left |
| 12 | `kama` (cast) | Left→Right |
| 13 (juu/tightest) | `-x`, `siyo x`, `siyo_biti x`, `jaribu x`, `azima x`, `azima_tenda x` | Right→Left |

`kama` binds **tighter** than every binary operator except unary — `a + b kama Neno` parses as
`a + (b kama Neno)`, not `(a + b) kama Neno`. Parenthesize explicitly when a cast should apply
to a larger expression.

### Arithmetic

```asili
weka a = 10 + 3   # 13
weka b = 10 - 3   # 7
weka c = 10 * 3   # 30
weka d = 10 / 3   # 3.333...
weka e = 10 % 3   # 1
weka f = 2 ** 8   # 256
```

### Comparison

```asili
5 == 5      # kweli
5 != 3      # kweli
5 > 3       # kweli
5 < 3       # si_kweli
5 >= 5      # kweli
3 <= 5      # kweli
```

### Logical

```asili
kweli na kweli      # kweli
kweli au si_kweli   # kweli
siyo kweli          # si_kweli
```

### Bitwise

Bitwise operators work on the integer representation of `Namba`.

```asili
12 na_biti 10       # 8   (AND)
12 au_biti 3        # 15  (OR)
12 xor_biti 10      # 6   (XOR)
siyo_biti 0         # -1  (NOT)
1 sogeza_kushoto 3  # 8   (<<)
16 sogeza_kulia 2   # 4   (>>)

# Symbolic aliases:
12 & 10              # 8
12 | 3               # 15
12 ^ 10              # 6
1 << 3               # 8
16 >> 2              # 4
```

Shift amounts outside `[0, 63]` are clamped silently rather than erroring:

```asili
1 sogeza_kushoto 64   # 1  (shift amount 64 clamped to 0, so 1 << 0)
8 sogeza_kushoto -1   # 8  (negative shift amount clamped to 0)
```

Binary (`0b...`) and hex (`0x...`) integer literals are **not** supported by the parser today
(decimal only, `PAR072`) — bitwise operators themselves work as documented, just spell operands
in decimal.

### Compound Assignment

```asili
weka n = 10
n += 5    # n = 15
n -= 3    # n = 12
n *= 2    # n = 24
n /= 4    # n = 6
```

`+=` also works on `Neno` (string append):

```asili
weka s = "Hello"
s += " World"   # "Hello World"
```

### Access Operators

| Waendeshaji | Maelezo | Mfano |
|---|---|---|
| `.` | Field or method access | `mtu.jina` |
| `[]` | Index access | `a[0]` |
| `[]?` | Index with error propagation | `a[0]?` |
| `::` | Enum variant or namespace path | `Rangi::Nyekundu` |
| `?` | Error propagation (postfix) | `a[i]?` |
| `->` | Return type annotation (not a true operator) | `kazi f() -> Namba` |

## Control Flow

### ikiwa / au_ikiwa / vinginevyo (if / else if / else)

```asili
weka alama = 75

ikiwa alama >= 90 {
  chapisha("Bora sana")
} au_ikiwa alama >= 60 {
  chapisha("Vizuri")
} vinginevyo {
  chapisha("Jaribu tena")
}
```

Value-producing conditionals can be used directly in declarations:

```asili
weka daraja = ikiwa alama >= 50 { "faulu" } vinginevyo { "feli" }
weka ujumbe = ikiwa n < 0 { "hasi" } au_ikiwa n == 0 { "sifuri" } vinginevyo { "chanya" }
```

The branches must produce compatible types.

### linganisha (pattern matching)

`linganisha` matches a value against literal patterns. The `_` arm is the default/catch-all,
and is required by the exhaustiveness checker even when preceding arms visibly cover every
case (e.g. `kweli`/`si_kweli` for `Ukweli`, or a struct/enum destructure that already covers
all fields).

```asili
weka n = 2
linganisha n {
  0 => { chapisha("sifuri") }
  1 => { chapisha("moja") }
  2 => { chapisha("mbili") }
  _ => { chapisha("nyingine") }
}
```

```asili
weka rangi = "nyekundu"
linganisha rangi {
  "nyekundu" => { chapisha("Hatari") }
  "njano"    => { chapisha("Tahadhari") }
  "kijani"   => { chapisha("Salama") }
  _          => { chapisha("Rangi isiyojulikana") }
}
```

Matching `Chaguo`:

```asili
weka val = kamusi_tupu()
val.ingiza("x", 42)
weka pata = val.pata("z")

linganisha pata {
  Hamna => { chapisha("Hakuna thamani") }
  _     => { chapisha("Thamani inapatikana") }
}
```

See [Data Structures](Data-Structures) for struct/enum/tuple destructuring patterns in
`linganisha`.

### Loops

**wakati (while):**

```asili
weka i = 0
wakati i < 5 {
  chapisha(i kama Neno)
  i = i + 1
}
```

**wakati milele (infinite loop):**

```asili
wakati milele {
  weka ingizo = omba("Ingiza neno: ")
  ikiwa ingizo == "toka" { vunja }
  chapisha("Ulisema: " + ingizo)
}
```

**kwa ... katika (for-in over a collection):**

```asili
weka namba = orodha(10, 20, 30, 40)
kwa x katika namba {
  chapisha(x kama Neno)
}
```

**kwa ... kutoka ... hadi (for range, exclusive of the end):**

```asili
# 0 up to (not including) 5
kwa i kutoka 0 hadi 5 {
  chapisha(i kama Neno)
}
```

### Loop Control

**vunja (break):**

```asili
weka n = 0
wakati kweli {
  n = n + 1
  ikiwa n >= 3 { vunja }
}
# n == 3
```

**endelea (continue):**

```asili
# Print only even numbers
kwa i kutoka 0 hadi 10 {
  ikiwa i % 2 != 0 { endelea }
  chapisha(i kama Neno)
}
```

**lebo (labels) for nested loops:**

```asili
lebo 'nje: wakati milele {
  kwa i kutoka 0 hadi 5 {
    ikiwa i == 3 { vunja 'nje }
  }
}
```

### tupa (drop) is not error-throwing

`tupa <jina>` removes a variable from scope entirely. There is no "throw a value" statement in
Asili — to signal an error, a function returns `Tokeo<T, E>` and the caller handles it with
`jaribu`/`?` or `linganisha` (see [Error Handling](Error-Handling)).

```asili
weka x = 5
tupa x   # x is no longer accessible after this point
```

## Functions

```asili
kazi salamu(jina: Neno) -> Neno {
  rejesha "Habari, " + jina
}
```

- `kazi` introduces a function.
- Parameters are `name: Type` pairs separated by commas.
- `-> Type` declares the return type (omit, or write `-> Tupu`, for void).
- `rejesha` returns a value.

```asili
weka jibu = salamu("Amara")
chapisha(jibu)    # Habari, Amara
```

Void functions:

```asili
kazi chapisha_kisanduku(ujumbe: Neno) -> Tupu {
  chapisha("┌─────────────┐")
  chapisha("│ " + ujumbe + " │")
  chapisha("└─────────────┘")
}
```

Multiple parameters — note that `kama` binds tighter than `+`, so casting a *sum* needs
explicit parens:

```asili
kazi ongeza(a: Namba, b: Namba) -> Namba {
  rejesha a + b
}

kazi umbiza_jibu(a: Namba, b: Namba, neno: Neno) -> Neno {
  rejesha ((a + b) kama Neno) + " " + neno   # a + b kama Neno would parse as a + (b kama Neno)
}
```

Recursive functions work as expected:

```asili
kazi sababu(n: Namba) -> Namba {
  ikiwa n <= 1 { rejesha 1 }
  rejesha n * sababu(n - 1)
}
```

### Parameters Are Immutable

Function parameters are immutable by default. Shadow with `weka` inside the body if you need a
mutable local copy:

```asili
kazi piga_mara_mbili(n: Namba) -> Namba {
  weka matokeo = n * 2
  rejesha matokeo
}
```

### Entry Point

```asili
leta matumizi

kazi kuu(hoja: Orodha<Neno>) -> Tupu {
  chapisha("Habari Dunia!")
}
```

`hoja` receives command-line arguments passed after the entrypoint. The CLI does **not** strip
a `--` separator — anything after `pata jenga --tenda` is passed through literally:

```bash
pata jenga --tenda hello world
```

### Struct Methods (shughuli ya)

Attach methods to a struct with `shughuli ya TypeName`. The method's first parameter must be
named `self`, typed with the owning struct:

```asili
umbo Mduara { r: Namba }

shughuli ya Mduara {
  kazi eneo(self: Mduara) -> Namba {
    rejesha 3.14159 * self.r * self.r
  }
}

weka m = Mduara { r: 5 }
weka e = m.eneo()
```

Full struct/trait/enum coverage is on [Data Structures](Data-Structures) and
[Type System](Type-System).

### Importing Modules

Standard library functions require an explicit import at the top of the file:

```asili
leta matumizi     # chapisha, omba, onyo, makosa
leta hisabati     # jumla, gawio, mzizi, sakafu, nk.
leta mfumo        # vigezo, pata_env, toka
```

## Learning Workflow

1. `pata njozi mradi_wangu` — scaffold a new project.
2. Edit `src/kuu.as`.
3. `pata jenga --tenda` — build and run.
4. `pata repl` — explore line-by-line.
