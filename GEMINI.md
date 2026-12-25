# GEMINI.md — Antigravity Operating Instructions for MONETA

> **Authority & Hierarchy:**
> 1. [AGENTS.md](AGENTS.md) is the **universal engineering constitution** for MONETA. Compliance is mandatory on every task.
> 2. [MONETA_BLUEPRINT.md](MONETA_BLUEPRINT.md) is the **master product, architecture, domain, security, and phase roadmap specification**.
> 3. This file (`GEMINI.md`) defines **Antigravity's concrete operating procedure** when working in this repository. It never overrides `AGENTS.md` or `MONETA_BLUEPRINT.md`.

---

## 1. Mandatory Pre-Task Orientation

Before proposing or writing code for any non-trivial task, the agent **must**:
1. Read [AGENTS.md](AGENTS.md) and the relevant sections of [MONETA_BLUEPRINT.md](MONETA_BLUEPRINT.md).
2. Check existing ADRs in `docs/adr/` relevant to the area being modified.
3. Inspect the current workspace files and `git status` to confirm the active development phase and existing symbols.
4. Explain to the user in plain, clear language what is being changed and why—never assume the user wants opaque code dumps without architectural rationale.

---

## 2. Phase & Scope Gate

- Confirm which phase (`Phase 0` through `Phase 8`) the request belongs to per [MONETA_BLUEPRINT.md](MONETA_BLUEPRINT.md).
- Respect the **macOS 26.0** minimum deployment target and keep Apple Foundation Models strictly optional behind an abstraction—never couple core financial workflows or UI availability to AI.
- Follow the **lean implementation strategy**: do not pull future-phase features or prematurely scaffold future-phase modules, persistence models, or services into earlier phases (e.g., Phase 1 covers only the native macOS shell, navigation, foundational design system, dependency injection, and mock/in-memory data).
- If a task requires a new external dependency, a schema change, a new module, or a change to module boundaries, **stop and request user approval** after explaining:
  - Impact on existing modules
  - Impact on financial correctness
  - Security and privacy impact
  - Performance impact
  - Database and migration compatibility
  - Maintainability trade-offs

---

## 3. Execution Protocol (Antigravity Workflow)

Follow the 8-step coding workflow from `AGENTS.md`:

1. **Inspect:** Locate exact files and symbols before editing (`rg`, `read_file`). Do not rely on memory for file paths or symbol names.
2. **Explain & Plan:** Present a short, concrete plan naming affected modules and files before executing large edits.
3. **Implement with Discipline:**
   - Keep `MonetaDomain` pure Swift + `Foundation` (no `SwiftUI`, `SwiftData`, or `AppKit`), and enforce module boundaries through Swift Package target dependencies and `internal` visibility wherever practical.
   - Reject `Float`, `Double`, and silent rounding in all financial models, arithmetic, FX conversions, and tests; follow ISO 4217 minor-unit precision and documented rounding boundaries.
   - Maintain Swift 6 strict concurrency safety (`Sendable`, actor isolation, `@MainActor` UI boundaries).
   - Follow the anti-overengineering rule: prefer clear, simple Swift types over speculative abstractions.
4. **Verify via Toolchain:**
   - Run `xcodebuild` / `swift test` after the final edit.
   - Verify zero new compiler warnings and zero unapproved warning suppressions.
   - For financial logic changes, run and report the specific financial invariant tests.
   - For SwiftData schema changes, verify versioned schema and migration tests.
5. **Audit Diff & Privacy:**
   - Review `git diff` before concluding.
   - Confirm no `print(...)` statements, unredacted `Logger` calls with financial values, hardcoded credentials, forbidden system imports in `MonetaDomain`, `Float`/`Double` monetary math, or placeholder stubs remain.
6. **Report Truthfully:**
   - Only cite file paths, symbol names, behaviors, and test/command outputs directly observed in this session.
   - State exact scope of tests run and clearly list any unverified or incomplete items.

---

## 4. Antigravity-Specific Constraints

- **No Silent Commits or Pushes:** Never run `git commit` or `git push` unless the user explicitly requests it after reviewing changes.
- **No Unapproved GitHub Mutations:** Never modify repository visibility, branch protection, labels, milestones, or project boards.
- **No Destructive File Overwrites:** Always inspect existing files before modifying or replacing them.
- **Documentation Sync:** When an approved change alters architecture, bounded contexts, schemas, or phase status, update the corresponding ADR (`docs/adr/`) and `MONETA_BLUEPRINT.md` in the same task.
