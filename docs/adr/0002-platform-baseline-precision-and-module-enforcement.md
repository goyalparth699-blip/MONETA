# ADR-0002: Platform Baseline (macOS 26.0), Financial Precision Policy, Enforceable Module Boundaries, and Lean Phasing

- **Status:** Accepted (Phase 0 Finalization)
- **Date:** 2026-12-26
- **Deciders:** MONETA Principal Architect & Repository Owner
- **Relates To:** [ADR-0001](0001-modular-native-macos-swiftui-swiftdata-sqlite.md)
- **Affected Scope:** Deployment baseline, financial arithmetic & FX invariants, Swift Package dependency graph, Phase 1+ module rollout

---

## Context

During the Phase 0 review of [ADR-0001](0001-modular-native-macos-swiftui-swiftdata-sqlite.md) and [MONETA_BLUEPRINT.md](../../MONETA_BLUEPRINT.md), four architectural areas required explicit, unambiguous decisions before Phase 1 Xcode project creation:

1. **Minimum Deployment Target vs. AI Coupling:** Locking the initial deployment target to `macOS 26.0` provides modern Swift 6, SwiftUI, and SwiftData APIs, but must not implicitly couple core financial architecture or availability to Apple Foundation Models.
2. **Financial Precision, Rounding, and Historical FX:** `Decimal` alone is insufficient without explicit ISO 4217 minor-unit rules, defined rounding boundaries, and historical exchange-rate immutability.
3. **Enforceable Module Boundaries:** Architectural layers should be enforced by the compiler wherever practical rather than relying purely on discipline, while honestly distinguishing compile-time guarantees from review/test checks.
4. **Lean Phased Implementation:** Scaffolding all future Phase 2–7 modules during Phase 1 would create dead abstractions and boilerplate before requirements are exercised.

---

## Decisions

### 1. Minimum Deployment Target (`macOS 26.0`) & AI Decoupling
- **Decision:** Set the initial Xcode macOS app and local Swift Package minimum deployment target to **`macOS 26.0`**.
- **AI Isolation Constraint:** `macOS 26.0` is an SDK/runtime baseline—not permission to couple the application to Apple Foundation Models. AI capabilities (Phase 6) must sit behind a domain-defined protocol (`FinancialInsightProvider` / `AIProvider`), and every core financial workflow (ledger, transfers, budgets, wealth, analytics, backups) must operate identically if AI is unsupported, disabled, or removed.
- **Implications:** Eliminates legacy macOS compatibility workarounds and allows modern Swift 6 / SwiftUI / SwiftData features from day one, while keeping the app functional on any `macOS 26.0+` system regardless of Apple Intelligence hardware/model availability.

### 2. Financial Precision, Rounding Boundaries, and Historical FX Policy
- **Decision:**
  - Monetary values use `Decimal` paired with an explicit ISO 4217 currency code (`Money`). Currency minor-unit scale (`2` for `INR`/`USD`, `0` for `JPY`, `3` for `KWD`, etc.) is governed by a deterministic `CurrencyRegistry`.
  - Intermediate calculations retain full `Decimal` precision with **no silent rounding** and **no arbitrary precision truncation**.
  - Rounding occurs **only at explicit, documented boundaries** (transaction settlement/posting, split allocation with deterministic remainder reconciliation, tax/fee calculation, and FX conversion) using an explicit `Decimal.RoundingMode` (`.bankers` default for neutral internal math; `.plain` only where documented to match external bank/tax rules).
  - Exchange rates are stored as `Decimal` with base/quote currency codes, timestamp, and provenance. Settled multi-currency transactions and historical valuations preserve the historical `ExchangeRate` and converted reporting-currency snapshot—never retroactively overwritten by newer spot rates.

### 3. Enforceable Module Boundaries (Compile-Time vs. Review/Test)
- **Decision:** Structure code in local Swift Package targets under `Packages/` with explicit `Package.swift` target dependencies and Swift `internal` access control for module internals.
- **Compile-Time Guarantees (Compiler Enforces):**
  - `MonetaDomain` declares zero package dependencies on persistence, UI, security, services, or feature targets.
  - Feature targets declare zero dependencies on each other or on `MonetaPersistence` internals, preventing cross-feature implementation access and circular dependencies.
- **Conventions Requiring Review & Automated Tests (Not Blocked by Package Graph Alone):**
  - Preventing `MonetaDomain` from importing system SDK frameworks (`SwiftUI`, `SwiftData`, `AppKit`) available in the macOS SDK.
  - Preventing `Float` or `Double` in monetary types, calculations, and FX rates.
  - Preventing `print()` or unredacted sensitive financial data in `os.Logger` calls.
  - Enforcing phase-gate scope discipline.

### 4. Lean Implementation Strategy
- **Decision:** Preserve the full target architecture in `MONETA_BLUEPRINT.md`, but create modules **only when their phase begins**.
- **Phase 1 Scope:** Create only the `MONETA` app shell (`macOS 26.0`, `NavigationSplitView`, sidebar/navigation, composition-root DI), `MonetaDesignSystem`, and minimal UI/mock interfaces needed to drive the shell—without premature `MonetaPersistence` schemas, statement parsers, investment engines, or AI providers.

---

## Trade-Offs & Consequences

- **Benefits:** Strong compile-time isolation between features and core layers, deterministic financial precision from the first line of Phase 2 code, zero dead Phase 4/6/7 scaffolding in Phase 1, and clean separation between OS baseline and AI availability.
- **Trade-Offs:** Adding a new module in a later phase requires editing `Package.swift` and the Xcode project file; static grep/review checks remain necessary alongside SwiftPM dependencies to catch forbidden system SDK imports or `Float`/`Double` usage.
- **Migration Impact:** None in Phase 0 (no persisted store exists yet). Sets binding invariants for `SchemaV1` in Phase 2.
