# Macros (Kielelezo!)

> **Status: design/spec stage — not yet implemented.** No macro syntax (`Kielelezo!`-style invocation or definition) exists anywhere in the lexer, parser, or AST — confirmed by grep across `core/lexer/src/*.rs` and `core/parser/src/*.rs`. There is no checklist entry for this subsystem in [implementation-status.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/implementation-status.md) at all — it doesn't appear in the phase checklist the way every other pending subsystem does. See [kielelezo-macros-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/kielelezo-macros-design.md) for the full design notes this page summarizes.

## What the spec commits to

The entire normative surface, from [docs/spec/06-tooling-and-ecosystem.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/06-tooling-and-ecosystem.md):

> **Kielelezo!** — Code-generation tools to reduce boilerplate and friction. Macro expansion and hygiene are part of the compiler pipeline; phased after parser and type checker are stable.

That's it — no syntax example, no distinction between declarative and procedural macros, no statement on hygiene semantics beyond naming "hygiene" as a prerequisite concern. Everything else below is open design space, not a gap between spec and implementation.

## The stated precondition, and whether it actually holds

[docs/spec/07-execution-and-roadmap.md](https://github.com/Asili-Programming/Asili/blob/main/docs/spec/07-execution-and-roadmap.md)'s dependency notes repeat the same gate: *"Macros: Require a stable AST and hygiene story; phase after parser and type checker are stable."*

The design doc treats this as a real, checkable claim rather than a scheduling placeholder — and finds it's not cleanly met yet:

- The semantic analyzer ("type checker") has open items of its own: the lifetime-inference strategy for the borrow checker is undecided (see [Design Decisions](Design-Decisions) and the Phase III entry in [Roadmap](Roadmap)), `SEM120` unconditionally rejects any reference-returning function, and `implementation-status.md`'s known-gaps list names several smaller analyzer holes (e.g. the builtin-method-call fallback silently accepting typo'd method names instead of raising a diagnostic).
- The AST is still growing new variants for existing spec commitments: `Mfululizo`/`Seti`/`Namba_Kuu`/`Namba_Sahihi` are recognized at the type-parsing level, but `Mfululizo` still has no `Value` backing (see [Data Shapes and Memory](Data-Shapes-and-Memory)).

None of this is disqualifying — "stable" doesn't have to mean "finished" — but the honest current state is **"actively growing," not "stable,"** so the spec's own precondition for starting macro work isn't unambiguously satisfied yet.

## Open design questions (unresolved)

**Declarative vs. procedural, or both?**
A declarative, pattern-substitution system (à la Rust's `macro_rules!`, or a simpler token-pasting scheme) is a much smaller undertaking than a procedural system, which would need to expose the AST to user-written expansion code — i.e. user code that runs *during compilation*. This interpreter has no "run this Asili code at compile time" mechanism today, so procedural macros imply a substantial new trust/sandboxing/API-surface question. Given the spec's stated goal ("reduce boilerplate and friction," not "enable compiler plugins"), a **declarative-only system is the more conservative and more clearly in-scope starting point** — recommended but not decided.

**Hygiene model.**
The spec names hygiene as a concern without specifying an approach. Options, in rough order of implementation cost:
1. No hygiene at all — simplest, historically error-prone (accidental variable capture between macro-generated and call-site code).
2. Syntactic hygiene via renamed/gensym'd identifiers for macro-internal bindings — Rust's actual approach, moderate complexity.
3. Full scope-tracking hygiene — most correct, most implementation work, arguably overkill for a "reduce boilerplate" feature.

The design doc recommends starting with option 2 (syntactic/gensym-style) as the Rust-precedent middle ground, but this is not decided.

**Invocation syntax.**
`Kielelezo!` (with the `!`) mirrors Rust's macro-invocation convention directly. Worth confirming this is intentional signal-following (the spec elsewhere borrows recognizable syntax where it doesn't conflict with the Swahili-keyword design) rather than a placeholder name, before committing lexer/parser grammar to it.

**Where expansion happens in the pipeline.**
The spec says expansion is "part of the compiler pipeline" but doesn't say where. Two candidates:
- Between parsing and semantic analysis — macros produce ordinary AST nodes that then get type-checked normally. This is the simplest integration point given the existing `tokenize → parse_tokens → semantic_check → evaluate` pipeline structure, and has a direct precedent: `#[sharti(...)]`'s conditional-compilation filter already runs as exactly this kind of pass (see `pata/cli/src/pipeline/` and [sharti-design.md](https://github.com/Asili-Programming/Asili/blob/main/docs/design/sharti-design.md)) — a pass that runs between parsing and semantic analysis and prunes/transforms the `Module`.
- Interleaved with semantic analysis itself, for macros that need type information to decide their expansion — a much harder problem.

Given the "reduce boilerplate" framing, a syntactic (pre-type-check) expansion model is almost certainly sufficient and is the design doc's default recommendation.

## Recommended order of work, if this phase starts

1. Explicitly re-confirm (or consciously waive) the "parser and type checker are stable" precondition — the honest current state is "actively growing."
2. Decide declarative-only vs. declarative+procedural (declarative-only recommended first).
3. Decide the hygiene model (syntactic/gensym-style recommended as the starting point).
4. Design expansion as a pipeline pass between parsing and semantic analysis, mirroring `#[sharti]`'s existing filter-pass structure, producing ordinary AST nodes that need no macro-specific changes in the existing semantic analyzer or evaluator.

## Relationship to other attributes

Macros are conceptually distinct from the system attributes already implemented — `#[jaribio]` (test marker), `#[sharti(...)]` (conditional compilation), and the stubbed `#[kiunganishi]` (FFI linkage). Those are all resolved by the compiler pipeline as metadata/filtering directives on existing AST nodes; `Kielelezo!` macros would generate *new* AST nodes from user-authored expansion templates — a different and larger mechanism. See [Design-Decisions](Design-Decisions#99-attributes) for the resolved decisions on attribute resolution order.
