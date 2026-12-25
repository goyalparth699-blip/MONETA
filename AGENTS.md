# AGENTS.md — MONETA Engineering Constitution

> **Scope:** Universal engineering rules binding on every human contributor and AI coding agent working in the MONETA repository.
> **Companion Documents:**
> - Product & system architecture: [MONETA_BLUEPRINT.md](MONETA_BLUEPRINT.md)
> - Antigravity-specific operating procedure: [GEMINI.md](GEMINI.md)
> - Architecture Decision Records: `docs/adr/`

---

## 1. Project Identity & Mission

- **Project:** MONETA (temporary working name) — a local-first, privacy-focused personal finance and wealth management application for **macOS**.
- **Target User:** A single individual managing personal finances, bank/cash/credit accounts, income, expenses, transfers, budgets, investments, liabilities, and financial analytics.
- **Core Priority Order:**
  1. Financial correctness and data integrity
  2. Security and user privacy
  3. Maintainability and architectural clarity
  4. Native Apple experience and performance
  5. Development speed (lowest priority when in tension with 1–4)

---

## 2. Non-Negotiable Technology Stack

MONETA is a **native Apple application**. Apple frameworks are the default choice.

### Approved Stack
- **Minimum Deployment Target:** macOS 26.0 (Apple Silicon native)
- **Language:** Swift 6 (strict concurrency checking enabled)
- **UI:** SwiftUI (with AppKit integration only where native macOS behavior requires it)
- **Persistence:** SwiftData backed by SQLite
- **Visualization:** Swift Charts
- **Core & Networking:** Foundation
- **Cryptography:** CryptoKit
- **Credential Storage:** Keychain Services
- **Local Storage & Backups:** FileManager
- **Optional Future Sync:** CloudKit (must never compromise local-first operation)
- **Optional On-Device Intelligence:** Apple Foundation Models (strictly optional capability behind an abstraction; core financial workflows must function identically without AI availability)

### Prohibited Technologies
Do **not** introduce any of the following:
- React, Electron, Node.js, or web-wrapped UIs
- Python as an application runtime or backend
- Firebase, PostgreSQL, Docker, Redis
- Unnecessary third-party frameworks or dependencies

### Dependency Gate
- Zero external third-party packages are permitted by default.
- Introducing any external dependency requires: (a) written justification explaining why Apple frameworks cannot meet the requirement, (b) security/license evaluation, and (c) explicit user approval before modifying project manifests.

---

## 3. Financial Engineering Laws (Critical & Inviolable)

1. **No Floating-Point Money:** Never use `Float` or `Double` for monetary amounts, balances, fees, taxes, exchange rates used in currency math, or totals.
2. **Exact Monetary Types & ISO 4217 Precision:** Use `Decimal` (or explicitly scaled integer minor units where documented) with currency-specific minor-unit precision governed by ISO 4217. Never perform silent rounding or introduce arbitrary precision truncation without documented rationale.
3. **Explicit Rounding Boundaries:** Retain full `Decimal` precision during intermediate calculations and apply explicit, documented `Decimal.RoundingMode` rules only at defined rounding boundaries (e.g., posting/settlement, split allocation with remainder reconciliation, tax/fee calculation, or FX conversion).
4. **Currency Baseline & Explicit Codes:** Support `INR` as the initial default currency while storing explicit ISO 4217 currency codes alongside every monetary value; never assume an implicit global currency in persistence or domain logic.
5. **Exchange-Rate Precision & Historical Preservation:** Store exchange rates using `Decimal` with explicit base/quote currencies, timestamp, and provenance. Preserve historical exchange rates and converted snapshots for past transactions and valuations; never retroactively recalculate settled history using current spot rates.
5. **No Double-Counting Transfers:** Transfers between owned accounts must never be counted as income or expense.
6. **Credit Card Settlement Integrity:** Credit card bill payments must not be counted as new expenses when the underlying card purchases have already been recorded as expenses.
7. **Investment Cashflow vs. Performance Separation:** Investment deposits, withdrawals, dividends/interest, fees, and internal transfers must be strictly distinguished from unrealized and realized market gains/losses.
8. **Provenance & Deduplication:** Every transaction must carry provenance metadata (manual entry, CSV import, PDF import, rule-generated, etc.) and deterministic duplicate-detection fingerprints.
9. **Immutable Audit Trail:** Preserve transaction history. Corrections must be auditable (reversal/adjustment entries or explicit audit records), never silent overwrites of historical facts.
10. **Non-Destructive Migrations:** Database schema migrations must preserve all existing user financial data and be covered by migration tests.
11. **No Silent Deletion:** Never silently delete financial records; use explicit user-confirmed archiving, voiding, or auditable reversal workflows.
12. **Deterministic & Tested Math:** All financial calculations must be deterministic (no locale/timezone surprises or nondeterministic iteration order) and covered by automated unit and invariant tests.

---

## 4. Security & Privacy Laws

1. **Prohibited Secrets:** Never store bank passwords, UPI PINs, OTPs, CVVs, or card PINs anywhere—not in SwiftData, UserDefaults, files, Keychain, or memory longer than strictly needed (and since scraping is forbidden, never collect them at all).
2. **No Secrets in Code or Logs:** Never hardcode keys, tokens, or personal financial data in source code, tests with real user data, or application logs.
3. **Keychain Only for Credentials:** Any future authorized API tokens or encryption keys must live exclusively in macOS Keychain Services.
4. **Least-Privilege Access:** Request minimal file-system entitlements (security-scoped bookmarks / user-selected file access via App Sandbox) and minimal network/system permissions.
5. **Untrusted Input Boundary:** Treat all imported files (CSV, PDF, OFX, etc.) and external payloads as untrusted. Enforce file size limits, format validation, sandboxed parsing, and user review before committing records.
6. **No Unauthorized AI Data Transmission:** Never send personal financial data to external AI services without explicit, informed user consent and data minimization.
7. **Fact vs. Estimate Separation:** AI-generated summaries, categorizations, estimates, or recommendations must be visibly and structurally distinguishable from verified ledger records.
8. **No Unauthorized Connectivity:** Never implement unofficial bank scraping, headless browser credential automation, or unauthorized financial APIs.
9. **Backup & Recovery:** Provide local-first backup export and verified restore mechanisms with integrity checks (CryptoKit).
10. **Privacy-Aware Logging:** Use `os.Logger` with privacy redaction; sensitive financial amounts, account identifiers, merchant names, and PII must never appear in ordinary logs.

---

## 5. System Architecture & Modularity Rules

1. **Architectural Style:** Apply a pragmatic combination of Clean Architecture, Domain-Driven Design (DDD), SOLID principles, Protocol-Oriented Programming, Dependency Injection, and modular feature isolation.
2. **Domain Independence:** The Domain layer (`MonetaDomain`) must remain completely independent of SwiftUI, SwiftData, AppKit, and external services (import `Foundation` only).
3. **Layer Separation:** Separate:
   - **Domain entities & value objects** (pure business rules and invariants)
   - **Persistence models** (`@Model` SwiftData types and schema versions)
   - **Data transfer objects (DTOs)** (import/export/AI payloads)
   - **Presentation models** (`@Observable` view states / SwiftUI views)
4. **Module Isolation & Enforceable Dependency Direction:**
   - Enforce module dependency restrictions at compile time via Swift Package target dependencies and Swift `internal` access control wherever practical.
   - Features communicate through clearly defined public interfaces/protocols, never by reaching into another feature's internal types or persistence queries.
   - Shared capabilities belong in core modules (`MonetaDomain`, `MonetaCore`, `MonetaPersistence`, `MonetaSecurity`, `MonetaDesignSystem`) introduced only in the phase that needs them.
   - Circular dependencies between modules are forbidden.
   - Distinguish compile-time enforcement (package target graph, `internal` visibility) from review/test-enforced rules (no `SwiftUI`/`SwiftData`/`AppKit` SDK imports in `MonetaDomain`, no `Float`/`Double` in financial logic).
5. **Bounded Contexts:** Maintain explicit boundaries between Accounts, Transactions, Transfers, Budgets, Liabilities, Investments, Portfolio Valuation, and Analytics.
6. **Anti-Overengineering Rule:** Every abstraction must solve an identifiable problem. Do **not** introduce microservices, distributed infrastructure, speculative factory hierarchies, complex event buses where direct calls suffice, or unmeasured caching/concurrency complexity.

---

## 6. Development Phases & Scope Discipline

Development is strictly sequenced across nine phases:

- **Phase 0:** Engineering Foundation
- **Phase 1:** UI Foundation
- **Phase 2:** Financial Core
- **Phase 3:** Money Management
- **Phase 4:** Wealth Management
- **Phase 5:** Analytics
- **Phase 6:** AI Integration
- **Phase 7:** Financial Connectivity
- **Phase 8:** Production Readiness

Rules:
- Do not skip phases or silently expand scope into later phases.
- Follow a **lean implementation strategy**: preserve the long-term modular architecture, but do not scaffold future-phase modules, persistence stores, or services prematurely. Each phase builds only the targets and capabilities required for that phase (e.g., Phase 1 implements only the macOS 26.0 shell, navigation, design system, dependency injection, and mock data).
- Each phase must satisfy its deliverables, acceptance criteria, and testing requirements in [MONETA_BLUEPRINT.md](MONETA_BLUEPRINT.md) before advancing.

---

## 7. Mandatory Coding & Review Workflow

Every significant implementation must follow this 8-step sequence:

1. **Inspect** existing architecture, files, and relevant blueprint/ADR sections.
2. **Explain** the intended change and any architectural or financial-logic implications.
3. **Present** a concise implementation plan.
4. **Identify** all affected files and modules.
5. **Implement** the change following Swift 6 and Clean Architecture rules.
6. **Build and run** relevant automated tests (including financial invariant and migration tests when applicable).
7. **Inspect** the resulting `git diff` for unintended edits, compiler warning suppressions, or leaked sensitive data.
8. **Report** accurately what changed, exact test/build results observed, and what remains incomplete.

### Absolute Prohibitions ("Never" List)
- Never rewrite working code without a clear, stated reason.
- Never delete existing functionality or weaken assertions to make tests pass.
- Never suppress compiler warnings without documented justification.
- Never introduce placeholder/stub implementations and present them as finished.
- Never modify financial calculation logic without adding or updating deterministic tests.
- Never make silent architectural changes; major architectural decisions require an ADR in `docs/adr/` and explicit user approval.

---

## 8. GitHub & Repository Governance

- Do not commit or push changes unless explicitly instructed by the user.
- Do not recreate or alter existing GitHub labels, milestones, or project fields.
- Do not change repository visibility, branch protection rules, or create unnecessary branches.
- Document significant architectural decisions as numbered ADRs under `docs/adr/` (reason, alternatives considered, benefits, trade-offs, migration implications).
