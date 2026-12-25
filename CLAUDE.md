# Ark — Claude Code Instructions

## Project Identity

**Ark** (English: the vessel) — Unified package manager CLI for AGNOS

- **Type**: Binary
- **License**: GPL-3.0-only
- **Min toolchain**: the `cyrius` pin in `cyrius.cyml` — the single source of truth, not restated here (`.cyrius-toolchain` was removed in 1.4.2)
- **Versioning**: SemVer (current version tracked in `VERSION` / CHANGELOG)
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Philosophy**: [AGNOS Philosophy & Intention](https://github.com/MacCracken/agnosticos/blob/main/docs/philosophy.md)
- **First-party standards**: [First-Party Application Standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md)
- **Recipe repo**: [zugot](https://github.com/MacCracken/zugot) — takumi build recipes

## Consumers

All AGNOS users (installs packages). Ark is the primary interface for package installation, removal, and management across the system.

## Development Process

### P(-1): Scaffold Hardening (before any new features)

0. Read roadmap, CHANGELOG, and open issues — know what was intended before auditing what was built
1. Test + benchmark sweep of existing code
2. Cleanliness check: `cyrius fmt --check src/*.cyr tests/*.*cyr fuzz/*.fcyr`, `cyrius lint src/*.cyr`, `cyrius vet src/main.cyr`, `cyrius deny src/main.cyr`, `cyrius doc src/*.cyr --check` (it lists the undocumented functions; the count may not grow, see the roadmap) (or `cyrius audit` for the full fmt/lint/docs/tests/bench sweep)
3. Get baseline benchmarks (`cyrius bench tests/ark.bcyr`)
4. Internal deep review — gaps, optimizations, security, logging/errors, docs
5. External research — domain completeness, missing capabilities, best practices, world-class accuracy
6. Cleanliness check — must be clean after review
7. Additional tests/benchmarks from findings
8. Post-review benchmarks — prove the wins
9. Documentation audit (see [Documentation Standards](#documentation-standards))
10. Repeat if heavy

### Work Loop / Working Loop (continuous)

1. Work phase — new features, roadmap items, bug fixes
2. Cleanliness check: `cyrius fmt --check src/*.cyr tests/*.*cyr fuzz/*.fcyr`, `cyrius lint src/*.cyr`, `cyrius vet src/main.cyr`, `cyrius deny src/main.cyr`, `cyrius doc src/*.cyr --check` (it lists the undocumented functions; the count may not grow, see the roadmap) (or `cyrius audit` for the full fmt/lint/docs/tests/bench sweep)
3. Test + benchmark additions for new code
4. Run benchmarks (`cyrius bench tests/ark.bcyr`)
5. Internal review — performance, memory, security, throughput, correctness
6. Cleanliness check — must be clean after review
7. Deeper tests/benchmarks from review observations
8. Run benchmarks again — prove the wins
9. If review heavy → return to step 5
10. Documentation — update CHANGELOG, roadmap, docs, ADRs, source citations (see [Documentation Standards](#documentation-standards))
11. Version check — VERSION, cyrius.cyml, src/types.cyr (`ARK_VERSION_STR`), recipe (in zugot) all in sync
12. Return to step 1

### Task Sizing

- **Low/Medium effort**: Batch freely — multiple items per work loop cycle
- **Large effort**: Small bites only — break into sub-tasks, verify each before moving to the next. Never batch large items together
- **If unsure**: Treat it as large. Smaller bites are always safer than overcommitting

### Refactoring

- Refactor when the code tells you to — duplication, unclear boundaries, performance bottlenecks
- Never refactor speculatively. Wait for the third instance before extracting an abstraction
- Refactoring is part of the work loop, not a separate phase. If a review (step 5) reveals structural issues, refactor before moving to step 6
- Every refactor must pass the same cleanliness + benchmark gates as new code

### Key Principles

- Never skip benchmarks
- Public enums stay forward-compatible — adding a variant must not break consumers
- Pure functions are side-effect-free; their results are always consumed, never silently discarded
- Every persisted type round-trips through (de)serialization (JSON via bayan)
- Feature-gate optional modules (`cyrius build --features <list>`) — consumers pull only what they need
- Zero panics/aborts in library code — failures propagate via `Result` (`Ok`/`Err`)
- All persisted types must have (de)serialization roundtrip tests
- Ark consumes zugot recipes — recipe parsing must be strict and validated
- Package integrity via SHA-256 verification on every install
- nous handles all dependency resolution — ark delegates, never reimplements

## DO NOT

- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add unnecessary dependencies
- Do not break backward compatibility without a major version bump
- Do not skip benchmarks before claiming performance improvements
- Do not bypass SHA verification on package installs
- Do not reimplement dependency resolution — that belongs in nous

## Documentation Standards

Documentation is not a phase — it is part of every step. Every P(-1) audit and every work loop cycle must verify documentation is current.

### Required Structure

```
Root files (required):
  README.md          — what it is, how to use it, quick start
  CHANGELOG.md       — every change, every version
  CLAUDE.md          — this file (Claude Code instructions)
  CONTRIBUTING.md    — how to contribute
  SECURITY.md        — vulnerability reporting
  CODE_OF_CONDUCT.md — community standards
  LICENSE            — GPL-3.0-only

docs/ (required):
  architecture/overview.md  — module map, data flow, consumers
  development/roadmap.md    — completed, backlog, future, v1.0 criteria

docs/ (when earned):
  adr/                      — architectural decision records (see below)
  guides/                   — usage guides, integration patterns
  examples/                 — worked examples with explanation
  standards/                — compliance, conformance, spec references
  compliance/               — regulatory, licensing, security compliance
```

### Architectural Decision Records (ADRs)

Record significant design decisions in `docs/adr/` using the format:

```
docs/adr/
  NNNN-short-title.md
```

Each ADR must include:
- **Context** — what problem or choice prompted the decision
- **Decision** — what was decided and why
- **Consequences** — what follows from this decision (trade-offs, constraints)
- **Status** — proposed / accepted / deprecated / superseded

Create an ADR when:
- Choosing between competing approaches (algorithms, data structures, protocols)
- Adopting or rejecting a dependency
- Changing a public API in a breaking way
- Choosing a performance trade-off (speed vs memory, latency vs throughput)

### Guides and Examples

- **Guides** (`docs/guides/`) — written for consumers of this project. How to integrate, common patterns, migration between versions.
- **Examples** (`examples/` or `docs/examples/`) — working code with comments explaining *why*, not just *what*. Every public API should have at least one example.

### Standards and Compliance

- **Standards** (`docs/standards/`) — reference external specifications this project implements or conforms to. Link to the spec, note the version, document any deviations.
- **Compliance** (`docs/compliance/`) — regulatory, licensing, or security compliance documentation. Audit results, certification status, known limitations.

### Source Citations (Required for Science/Math/Domain Projects)

For projects that implement scientific, mathematical, financial, or domain-specific algorithms:

**In code** — every algorithm, formula, constant, or domain model must cite its source.

**In docs** — maintain a `docs/sources.md` or `docs/references.md` that lists:
- Every paper, textbook, or specification the project draws from
- URLs to freely available versions where possible
- Which module or function uses which source
- Why a particular source was chosen over alternatives

**The standard**: a reviewer unfamiliar with the domain should be able to trace any algorithm back to its origin and verify the implementation against the published source. No magic numbers. No undocumented formulas. No "trust me, this is how it works."

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Performance claims MUST include benchmark numbers. Breaking changes get a **Breaking** section with migration guide.
