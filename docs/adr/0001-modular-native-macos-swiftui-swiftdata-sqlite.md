# ADR-0001: Modular Native macOS Architecture Using Swift 6, SwiftUI, SwiftData, and SQLite

- **Status:** Accepted (Phase 0 Foundation)
- **Date:** 2026-12-26
- **Deciders:** MONETA Principal Architect & Repository Owner
- **Affected Scope:** Entire MONETA macOS application foundation

---

## Context

MONETA is a single-user, local-first personal finance and wealth management application for macOS. Its primary requirements are:
1. Strict financial correctness (exact decimal/minor-unit arithmetic, auditable history, zero double-counting).
2. High privacy and security (sensitive financial records remain on-device, Keychain for credentials, untrusted file isolation, opt-in AI processing).
3. Native macOS look, feel, keyboard navigation, performance, and system integration on Apple Silicon.
4. Long-term maintainability and controlled evolution across nine structured phases (Phases 0–8), from basic ledger tracking to wealth management, analytics, and on-device/consented AI insights.

We must choose the core application framework, persistence architecture, and modularization strategy before creating the Xcode project.

---

## Decision

We will build MONETA as a **modular native macOS application** using:
- **Language:** Swift 6 with strict concurrency enabled.
- **UI & Platform:** SwiftUI as the primary presentation framework, Swift Charts for financial visualizations, and targeted AppKit bridging only where macOS-native capabilities require it (e.g., menu bar, advanced window/toolbar/file panel behaviors).
- **Persistence:** SwiftData backed by SQLite, isolated behind repository interfaces and explicit `VersionedSchema` / `SchemaMigrationPlan` definitions.
- **Architecture:** Modular Swift Package layers + feature modules inside a single macOS app target:
  - `MonetaDomain` (pure Swift + `Foundation`; zero UI or persistence imports)
  - `MonetaPersistence` (SwiftData `@Model` entities, mappers, repositories, migrations)
  - `MonetaSecurity` (Keychain, CryptoKit hashing/checksums, file validation, privacy-safe logging)
  - `MonetaDesignSystem` (shared SwiftUI tokens, currency/date formatters, reusable components)
  - `MonetaServices` (statement importers, backup/restore, later AI & market price adapters)
  - Feature modules (`Dashboard`, `Accounts`, `Transactions`, `MoneyManagement`, `Wealth`, `Analytics`, `AIAssistant`) introduced incrementally by phase.

---

## Alternatives Considered

1. **Cross-Platform Framework (Electron / React / TypeScript + SQLite)**
   - *Rejected:* Violates the non-negotiable native Apple stack; introduces heavy memory footprint, non-native macOS ergonomics, Node/npm supply-chain surface, and weaker integration with Keychain, Swift Charts, and Apple Foundation Models.
2. **Core Data Directly (without SwiftData)**
   - *Deferred / Not Chosen as Primary:* Core Data is mature, but SwiftData (on macOS 26 SDK / Swift 6) provides Swift-native model declarations, `VersionedSchema` / `SchemaMigrationPlan`, and natural SwiftUI integration while still storing in SQLite. Isolating persistence behind repository interfaces in `MonetaPersistence` keeps the domain independent if lower-level SQLite/Core Data optimization is ever required later.
3. **Raw SQLite / Third-Party ORM (e.g., GRDB)**
   - *Rejected for Phase 0–2:* Introduces an external dependency without a demonstrated need. Apple's SwiftData + SQLite satisfies Phase 0–5 requirements natively.
4. **Monolithic Single-Target App Without Domain Isolation**
   - *Rejected:* Tightly coupling SwiftUI views directly to `@Model` persistence classes makes deterministic financial invariant testing brittle, blurs bounded contexts (e.g., transfers vs. expenses), and creates circular dependencies as wealth and analytics modules grow.
5. **Microservices / Local Background Daemon Architecture**
   - *Rejected:* Violates the Anti-Overengineering Rule. A single-user local macOS app does not need IPC/daemon complexity at initialization; Swift concurrency actors provide background isolation cleanly in-process.

---

## Benefits

- **Financial Integrity & Testability:** Pure `MonetaDomain` allows fast, deterministic Swift Testing / XCTest suites for `Decimal` math, transfer pairing, and credit-card invariants without spinning up UI or SQLite.
- **Native Performance:** Runs natively on Apple Silicon (M5 / macOS 26) with SwiftUI, Swift Charts, and Swift Concurrency.
- **Zero Third-Party Supply-Chain Risk:** Relies solely on Apple SDK frameworks.
- **Controlled Evolution:** Feature modules and repository boundaries prevent changes in Investments (Phase 4) from destabilizing Core Transactions (Phase 2).

---

## Trade-Offs

- **Mapping Overhead:** Separating domain entities (`struct`) from SwiftData `@Model` classes requires explicit mapper code between `MonetaDomain` and `MonetaPersistence`. We accept this small boilerplate to protect domain purity and migration safety.
- **SwiftData Constraints:** Complex analytical queries or bulk imports may hit SwiftData predicate or batch-performance limits. Mitigation: keep aggregate projections and batch import logic isolated inside `MonetaPersistence` where targeted optimization (e.g., background `ModelActor`, indexed fields, or precomputed snapshots) can be applied without touching `MonetaDomain` or UI views.
- **macOS 26 SDK Baseline:** Targets modern macOS APIs rather than legacy macOS versions, which aligns with the project environment and single-user target.

---

## Migration & Compatibility Implications

- All SwiftData `@Model` types must reside exclusively in `MonetaPersistence` under a `VersionedSchema` from `SchemaV1` onward.
- Every schema evolution requires an explicit `SchemaMigrationPlan` stage and automated migration test using real fixture stores before merging.
- Domain models never leak `@Model` persistence identities or internal SQLite row IDs as business logic; stable `UUID` identifiers are owned by the domain.

---

## Consequences

- `MonetaDomain` package/target must enforce zero imports of `SwiftUI`, `SwiftData`, or `AppKit`.
- Views must consume presentation state and domain/application services rather than embedding financial arithmetic or raw SwiftData mutation logic directly in SwiftUI view bodies.
- Future ADRs will document major choices such as monetary minor-unit vs. `Decimal` scale rules, statement parser architecture, backup encryption format, and AI provider boundaries.

---

## Amendments & Related Decisions

- **2026-12-26 (Phase 0 Finalization):** Original decision history preserved above. See [ADR-0002](0002-platform-baseline-precision-and-module-enforcement.md) for the approved Phase 0 refinements establishing the `macOS 26.0` minimum deployment target (with AI decoupling), ISO 4217 precision and historical FX rules, compile-time vs. convention-enforced module boundaries, and the lean phased module-creation strategy.
