Normative source: [docs/howto/03-format-code.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/03-format-code.md) · [docs/howto/04-validate-docs.md](https://github.com/Asili-Programming/Asili/blob/main/docs/howto/04-validate-docs.md) · linter source: [pata/lint/src/rules/](https://github.com/Asili-Programming/Asili/tree/main/pata/lint/src/rules)

# Formatting and Linting

Three `pata` subcommands cover code quality: `pata nadhifu` (formatter), `pata kagua` (style/best-practice linter, the `pata-lint` rules, also wired into diagnostics via Mwalimu), and `pata thibitisha` (CI-style publishing gate).

## `pata nadhifu` — formatter

```bash
pata nadhifu              # format whole project in place
pata nadhifu src/kuu.as   # format one file
pata nadhifu --kagua      # check mode: no writes, exit 1 if unformatted
pata nadhifu --diff       # never writes; prints a unified diff of what would change
pata nadhifu --kagua --json   # machine-readable {sawa, jumla, yamebadilishwa: [paths]}
```

Write mode prints `imekamilika: mafaili N yalikaguliwa, M yamebadilishwa`. Check mode prints `sawa: mafaili yote N yako katika muundo sahihi` (exit 0) or `format haijafuata viwango: mafaili N/M` (exit 1) — use check mode in CI. `--diff` prints a `---`/`+++`-headed unified-diff body per changed file (via the `similar` crate) instead of writing; `--json` (combinable with `--kagua`) prints structured output instead of text, naming exactly which files changed.

### How it actually works

`pata nadhifu` is **token-stream-driven, not AST-based** (`pata/fmt/src/format.rs`): it re-tokenizes the input via `tokenize_with_trivia` (capturing comments as trivia, since they aren't part of the AST) and re-emits tokens with layout rules driven by token kind and brace/paren nesting depth. A full CST/lossless-syntax-tree rewrite was rejected because AST nodes only carry a start line/column today, not an end span — span-slicing the original source isn't viable without a larger AST change.

On a lex error (e.g. an unterminated string), it **falls back to returning the input unchanged** rather than panicking or producing a mangled partial rewrite — `pata nadhifu` is meant to be safe to run on in-progress, possibly-invalid source.

**Status: real rewrite, data-safety issue fixed.** The previous implementation was a naive line-based `String::replace` transform that could corrupt string literals containing `{`/`}`/`,` (`chapisha("a, b")` could come out mangled) — this has been replaced entirely. The current token-stream printer never touches token contents, so string/char literals survive unchanged by construction, not by luck. Comments (`#`/`//`) are preserved in place instead of silently discarded. Call/index syntax hugs its target (`foo(x)`, `a[0]`); generic type brackets hug (`Orodha<Neno>`) without being confused with comparison operators; a single blank line between top-level declarations is preserved. Formatted output was verified idempotent (a second pass reports zero changes) across every file under `examples/`, and every example project was built and run through `pata jenga --tenda` before and after formatting with byte-identical output.

Two subtler bugs were also found and fixed along the way, worth knowing about if you're touching the formatter's own code: the lexer's char-literal token is an internal debug-repr string (`CHAR:A` for `'A'`) that needed re-escaping into real `'A'` syntax on output, not printed verbatim; and string literal tokens store their *decoded* content (a real newline byte, not the two characters `\`+`n`), which also needed re-escaping rather than raw pass-through — both would otherwise have silently corrupted a second format pass. See [docs/design/nadhifu-formatter-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/nadhifu-formatter-design.md).

`pata thibitisha` requires the project to already be in canonical format — if it fails with `mafaili hayajafuata muundo sahihi: tumia \`pata nadhifu\` kwanza`, run `pata nadhifu` first. This gate is now trustworthy in a way it previously wasn't (see [Production Readiness](Production-Readiness)).

---

## `pata kagua` — linter

Runs the `pata-lint` rules (`pata_lint::lint_source_with_config`) as `pata kagua [njia]` — they also run as part of Mwalimu's on-type diagnostics (lex/parse/semantic/**lint** all run on each edit). There is no separate `pata-lint` binary.

```bash
pata kagua src/kuu.as
pata kagua                   # the current directory, recursively (skips kilele/ and hidden dirs)
pata kagua --makosa-tu src/  # errors only, suppress lint-stage warnings
```

Each finding prints as `<file>:<line>:<column> (<code>): <message>`; a clean file prints `✓ <file> - hakuna tatizo lililopatikana`. Exit 1 when a file can't be read or parsed (the rest are still linted) and, without `--makosa-tu`, when any finding is reported; exit 2 for a bad argument. CI runs `pata kagua --makosa-tu` over every example.

`.asi` interface-stub files are always skipped by directory recursion — they're bare signatures for `InterfaceRegistry`'s lenient line-based reader, not full `.as` grammar, so the real parser would always reject them.

### The real rule set (8 rules)

Sourced directly from `pata/lint/src/rules/{naming,style,best_practices,logic}.rs` — `lib.rs` wires all four modules into `lint_source`. Every rule's severity and, where applicable, its options (e.g. LINT101's line-count threshold) are configurable per-project via `pata.toml`'s `[lint.rules]` table, including disabling a rule entirely with `severity = "ignore"`.

| Rule ID | File | What it checks | Message (Swahili) |
|---|---|---|---|
| `LINT001` | `naming.rs` | Function name isn't `snake_case` and isn't Swahili (has a non-ASCII char) | `jina la kazi '<name>' linapaswa kuwa snake_case au Kiswahili` |
| `LINT002` | `naming.rs` | Struct name isn't `PascalCase` | `jina la umbo '<name>' linapaswa kuwa PascalCase` |
| `LINT003` | `naming.rs` | Constant name isn't `UPPER_CASE` | `jina la thabiti '<name>' linapaswa kuwa UPPER_CASE` |
| `LINT101` | `style.rs` | Function body has more than 50 statements (configurable via `[lint.rules.LINT101] options.line_limit`) | `kazi '<name>' ina kauli <N> — fikiria kuigawanya` |
| `LINT201` | `best_practices.rs` | A string literal appears **more than once** (genuine repetition, not just >5 literals total) — top 5 repeated literals summarized | `maneno <N> yanarudiwa bila kubadilika — fikiria kuyafanya thabiti: "<lit>" x<n>, ...` |
| `LINT202` | `best_practices.rs` | Public-looking function (excludes `kuu` and anything starting `test_`) has no `#` doc comment line directly above it (skipping over `#[...]` attribute lines) | `kazi '<name>' haina maelezo (doc comment)` |
| `LINT203` | `best_practices.rs` | File has `leta` imports but zero functions | `faili lina leta lakini hakuna kanuni inayoyatumia` |
| `LINT301` | `logic.rs` | A `weka`/`thabiti` local binding is never referenced anywhere else in its function body — deliberately conservative: only local `Stmt::Let` bindings (not `for`-loop variables or `match`-arm patterns), function-scoped (not block-scoped, so shadowing has a small false-negative bias rather than false positives), and a name starting with `_` is never flagged (the "intentionally unused" escape hatch) | `kigezo '<name>' hakijatumika popote kwenye kazi '<func>'` |

Notes on real behavior, not just intent:

- **LINT201 was previously broken** and is a good example of why to trust source over docs: it used to count *all* string literals in a file and flag anything over 5 as "repeated," even when none actually repeated (common in demo/fixture code with many distinct one-off messages). It was fixed to genuinely check for repetition — the current source reflects the fix.
- **LINT001**'s "Swahili" check is just "contains a non-ASCII character," not a real dictionary/language check.

---

## `pata thibitisha` — verification gate

```bash
pata thibitisha
pata thibitisha --kiwango-cha-jaribio 80   # opt-in test-coverage ratio check, 0-100
pata thibitisha --json
```

Runs **every** check below and reports all of their results, not just the first failure — one run
surfaces every problem instead of fixing them one at a time across repeated invocations. Text mode
prints one `[SAWA]`/`[KOSA] <jina> - <ujumbe>` line per check. Success: `thibitisha: sawa`, exit 0.
Failure: exit 1, message lists every failing check's name and detail. `--json` prints
`{sawa, ukaguzi: [{jina, sawa, ujumbe}]}` instead — one entry per check, for CI/editor integration.

### What it checks today (confirmed against `pata/cli/src/commands/thibitisha.rs`)

1. **Project compiles** (`pata jenga`'s compile step runs first, and is the one hard prerequisite —
   nothing else below can meaningfully run against a project that doesn't compile; this also
   exercises `SEM105` trait-signature checking for any impl that already names a trait).
2. **Public documentation coverage** (`nyaraka`) — every `umma kazi`, `umma umbo`, `umma sifa` needs a `///`-style doc comment directly above it:

   ```asili
   /// Adds two numbers.
   umma kazi jumla(a: Namba, b: Namba) -> Namba {
     rejesha a + b
   }
   ```

   Missing one fails: `nyaraka zimekosekana kwa kazi ya umma '<name>' kwenye <file>:<line>`.
3. **Trait completeness, project-wide** (`ukamilifu_wa_sifa`) — every `sifa` reachable from the project (local or `leta`-ed from a dependency/`.asi` stub) must have at least one impl somewhere in the project. This is distinct from `SEM105` (which only fires when an impl already names a trait but gets the signature wrong) — a trait with **zero** impls anywhere was previously invisible. Failure: `sifa '<name>' haina utekelezaji wowote kwenye mradi huu`. Built-in seeded traits (`Inasomeka`/`Inandikika`) are exempt.
4. **FFI-safety of `#[kiunganishi]` signatures** (`usalama_wa_ffi`) — every parameter/return type of a `#[kiunganishi]`-tagged function must be a C-ABI-safe primitive (`Namba`, `Ukweli`, `Herufi`, `Tupu`, `Anuani`, or fixed-width `Biti*`/`uBiti*`) — not `Orodha`/`Kamusi`/a struct/any heap-owning type. Failure: `kazi ya kiunganishi '<name>' hoja '<param>' ina aina isiyo salama kwa ABI ya C: <type>`.
5. **Type stability against the last git-tag version** (`uthabiti_wa_aina`) — diffs the project's current public signatures against the `v<toleo>` git tag baseline (when one exists), flagging a removed public item, changed param/return type, changed arity, or changed trait signature.
6. **Formatting** (`umbizo`) — project must already be in canonical `pata nadhifu` form. Failure: `mafaili hayajafuata muundo sahihi: tumia \`pata nadhifu\` kwanza`.
7. **Test coverage ratio** (`kiwango_cha_jaribio`) — opt-in only, via `--kiwango-cha-jaribio <0-100>` (minimum percentage of `#[jaribio]` functions relative to public `kazi`). Not enforced, and not included in `--json`'s `ukaguzi` array, unless the flag is passed.

### Not yet checked

- **Full ABI compatibility** against a declared C signature — there's no C-signature declaration syntax yet (`kiungo`/FFI is a Phase IV stub, see [Package Management](Package-Management) and [Standard Library](Standard-Library)). The FFI-safety check above (#4) is the real, checkable prerequisite for this, not a placeholder for it.
