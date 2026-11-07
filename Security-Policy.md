# Security Policy

See also: [SECURITY.md](https://github.com/Asili-Programming/Asili/blob/main/SECURITY.md) in the repository (canonical version).

## Reporting a vulnerability

If you believe you have found a security vulnerability in the Asili implementation or tooling (e.g. parser, evaluator, CLI, LSP, or build pipeline), please report it in a way that allows maintainers to address it before public disclosure.

**Do not** open a public GitHub issue for security-sensitive bugs.

**Preferred:** contact the maintainers privately (e.g. via the repository's listed contact or a dedicated security contact, if one is published). Include:

- A short description of the issue.
- Steps or code to reproduce.
- Impact (e.g. denial of service, unexpected code execution, information exposure).
- Any suggested fix or mitigation, if you have one.

**Note:** as of this writing, `SECURITY.md` does not list a specific contact address or dedicated security email — it points to "the repository's listed contact or a dedicated security contact, if one is published." Check the [repository](https://github.com/Asili-Programming/Asili) directly for the current contact method before reporting; this page will not invent one.

Maintainers will acknowledge the report and work with you on a fix and disclosure timeline. There is no formal bug bounty program at this time.

## Scope

- **In scope:** the Asili compiler, evaluator, CLI (Pata), LSP (Mwalimu), drivers, and standard library implementation — Rust code and build artifacts.
- **Out of scope:** third-party dependencies are covered by their own security policies; report issues in those projects to their respective maintainers. Specification or documentation mistakes that do not directly cause exploitable behavior are best reported as normal issues or PRs, not security reports.

## Security-related design

- The language and runtime are designed so that standard execution is memory-safe within the evaluator — no unsafe execution of user Asili code as native code.
- Optional FFI or syscall modules (`kiungo`, `syscall`) may expose platform behavior and should be used with care.
- Build and test pipelines (e.g. CI) should not consume untrusted Asili source or config without isolation appropriate to your environment.

## See also

- [Code of Conduct](Code-of-Conduct)
- [Contributing](Contributing)
