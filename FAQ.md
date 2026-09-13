# FAQ

Answers here are drawn directly from the README and the formal specification (`docs/spec/01-philosophy-and-edp.md`, `docs/spec/08-resolved-decisions.md`), not paraphrased marketing copy. Where the docs don't take a position, this page says so instead of guessing.

## Why Swahili keywords?

Asili's design rests on four pillars set out in `docs/spec/01-philosophy-and-edp.md`:

| Pillar | Swahili | Meaning |
|--------|---------|---------|
| **Lugha-Mama** | Identity | Swahili is the logic; programming is done in the user's primary conceptual language. |
| **Nguvu** | Performance | Zero-cost abstractions; Asili targets C/Rust-class performance. |
| **Uwazi** | Transparency | No hidden behavior; allocations and system calls are explicit where it matters. |
| **Umoja** | Unity | One toolchain (Pata) for learning, applications, and embedded systems. |

The **Lugha-Mama** ("mother tongue") pillar is the direct answer: the premise is that logic expressed in a programmer's own primary conceptual language is more direct than logic mediated through a second language's vocabulary (English keywords), while the other three pillars commit the project to not trading that off against runtime performance, predictability, or tooling coherence.

## What is the Environmental Diagnostic Protocol (EDP)?

The EDP is Asili's name for its compilation/execution pipeline, specified as five stages where types and tooling form a **Substrate** that ensures **Validation** before **Projection**:

1. **Foundation** — source files (`.as`, `.asi`) and the `pata.toml` manifest.
2. **Friction** — the **Mwalimu** LSP provides a "Context Map" for error recovery and diagnostics.
3. **Synthesis** — the core (**Kiini**) transforms tokens into Asili Bytecode (`.asb`).
4. **Validation** — strict-but-inferred type checking.
5. **Projection** — deployment via the driver layer (Terminal, Wasm, Bare-Metal).

The name is deliberate: each stage is framed as diagnosing and resolving "friction" (errors, type mismatches, ownership violations) as early as possible, with Mwalimu expected to provide rich Context Maps for ownership/borrowing errors specifically — showing where values are created, moved, borrowed, and dropped — so friction is resolved at the Foundation/Validation stages rather than at runtime.

## What license is Asili under?

**GNU General Public License v2.0** (GPLv2), confirmed by the `LICENSE` file at the repository root and stated in the README.

## Can I write Asili code in English?

**Source keywords: no.** `docs/spec/08-resolved-decisions.md` section 9.2 ("Syntax and keywords") and the rest of the spec define the keyword set entirely in Swahili (`kazi`, `weka`, `ikiwa`, `linganisha`, `rejesha`, `kwa`, `wakati`, and so on) with no documented English keyword alternative or dual-keyword mode. As of 0.3.0, CLI flags are also **Swahili-only with no English fallback** (`--check`→`--kagua`, `--filter`→`--chuja`, `--fail-fast`→`--simama-haraka`; English aliases for `--help`/`--target`/`--out`/`--profile` were removed) — see the [Changelog](Changelog).

**Documentation and REPL help: yes, partially.** The REPL's built-in help topics are bilingual — `docs/repl/` is split into `sw/` (Swahili, default) and `en/` (English) topic trees, and `?lugha en` / `?lugha sw` switches which tree `pata repl`'s `?mada`/`?topic` commands read from for the rest of the session. This only affects help-doc language, not the language you write programs in.

## How does Asili compare to other teaching-first or localized-syntax languages?

The spec and README don't stake out an explicit comparison to other localized-keyword or education-focused languages, so this page won't invent one. What the docs do establish concretely: Asili is not positioned as education-only — the **Umoja** pillar explicitly commits to "one toolchain for learning, applications, and embedded systems," and the architectural philosophy section describes a multi-paradigm language (functional, OOP, imperative) with an ownership/borrowing memory model by default, targeting Terminal, Browser (Wasm), Cloud (API), and Embedded (bare metal) — closer in ambition to a general-purpose systems-capable language than a teaching-only DSL.

## What's the memory model?

Ownership and borrowing by default, per `docs/spec/01-philosophy-and-edp.md`'s architectural philosophy section. Managed/GC-style memory (`Kasha_GC<T>`) is available only via opt-in modules, not the default. `wazi` (unsafe) blocks remain the escape hatch for manual memory and raw pointers.

## What does the concurrency model look like?

`tenda` spawns lightweight, described in the philosophy doc as "(green) threads." Note: the resolved-decisions doc (section 9.11) records that the actual implemented scheduling model is **1:1** — each `tenda` maps to one real OS thread (`std::thread`), not an M:N green-thread scheduler — chosen for buildability, since M:N needs a real scheduler/task-queue runtime the codebase doesn't have yet. See [Concurrency and Async](Concurrency-and-Async) for the full API (`njia`, `fungo`).

## What phase is the project in — is it production ready?

Short answer: no, not yet, and the project doesn't claim otherwise. For the real phase-by-phase status and the concrete list of gaps between current state and production use, see:

- [Roadmap](Roadmap) — phase-by-phase implementation status.
- [Production Readiness](Production-Readiness) — gaps between current state and production use.

This FAQ won't duplicate those; they're kept current independently.

## Where do I raise questions that aren't covered here?

Open an issue in the repository for questions about contribution workflow, architecture, or the specification — see [Contributing](Contributing).
