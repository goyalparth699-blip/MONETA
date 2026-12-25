# MONETA_BLUEPRINT.md — Master Architecture, Domain & Roadmap Specification

> **Document Role:** Single source of truth for MONETA's product vision, system architecture, financial domain rules, data & persistence design, security & threat model, testing strategy, and phased execution plan.
> **Governing Constitution:** [AGENTS.md](AGENTS.md)
> **Antigravity Operating Guide:** [GEMINI.md](GEMINI.md)
> **Architecture Decision Records:** [ADR-0001](docs/adr/0001-modular-native-macos-swiftui-swiftdata-sqlite.md), [ADR-0002](docs/adr/0002-platform-baseline-precision-and-module-enforcement.md)

---

## 1. Project Identity & Product Vision

**MONETA** (working name) is a **local-first, privacy-focused personal finance and wealth management application built natively for macOS**. It serves a single individual managing multi-account cash flows, credit liabilities, budgets, recurring obligations, investments, and long-term net worth—without surrendering financial privacy to third-party cloud aggregators or cross-platform runtimes.

### Target Platform & Development Baseline
- **Minimum Deployment Target:** **macOS 26.0** (Apple Silicon native)
- **Toolchain Baseline (Phase 0):** Xcode 27.3, Apple Swift 6.4.4 (strict concurrency), `arm64-apple-macosx26.0`
- **Hardware Reference:** Apple Silicon MacBook Pro (M5, 24 GB unified memory)
- **Repository:** `https://github.com/goyalparth699-blip/MONETA`

#### Deployment Target & AI Decoupling Implications (`macOS 26.0`)
1. **Modern Native API Baseline:** Targeting `macOS 26.0` avoids legacy macOS `< 26.0` compatibility shims and enables modern Swift 6 concurrency, SwiftUI desktop ergonomics, and SwiftData capabilities from Phase 1 onward.
2. **No Implicit AI Coupling:** Choosing `macOS 26.0` is **not** permission to couple MONETA's architecture or core workflows to Apple Foundation Models.
3. **Optional AI Abstraction:** Apple Foundation Models (Phase 6) must sit behind a domain-defined protocol (`FinancialInsightProvider`). Core financial functionality—accounts, transactions, transfers, budgets, investments, analytics, and backups—must operate identically when AI is unavailable, unsupported on a specific Mac, or disabled by the user.

### Long-Term Product Modules (A–G)
1. **A. Dashboard:** Net worth, total assets vs. liabilities, income & expenditure overview, account balances, monthly financial summary, recent transactions, financial trends.
2. **B. Accounts:** Multiple bank accounts, cash accounts, credit cards, account balances, account-level transaction histories.
3. **C. Transactions:** Income, expenses, transfers, refunds, categories, merchant information, search/filtering/sorting, CSV/PDF statement imports with duplicate detection and provenance.
4. **D. Money Management:** Monthly budgets, spending categories, recurring transactions, bills and subscriptions, savings goals.
5. **E. Wealth Management:** Stocks, mutual funds, ETFs, other supported investments, portfolio valuation, investment performance (separating cashflows from gains/losses), asset allocation.
6. **F. Analytics:** Spending analysis, income trends, cash flow, net worth history, category breakdowns, investment performance.
7. **G. AI Financial Assistant:** Natural-language financial queries, spending explanations, financial summaries, budget insights, pattern detection, strictly user-controlled processing, and explicit separation between verified facts, estimates, and recommendations.

---

## 2. Non-Negotiable Technology Stack

| Layer / Capability | Approved Apple Technology | Prohibited Alternatives |
|---|---|---|
| Language & Concurrency | Swift 6 (strict concurrency, `Sendable`, Actors) | JavaScript, TypeScript, Python, Node.js |
| User Interface | SwiftUI + AppKit (only where macOS requires it) | React, Electron, HTML/CSS wrappers |
| Data Visualization | Swift Charts | Third-party JS/HTML chart bridges |
| Persistence | SwiftData backed by SQLite | PostgreSQL, Firebase, Dockerized DBs, Redis |
| Core & File I/O | Foundation, FileManager (App Sandbox / Security-Scoped URLs) | Unsandboxed shell helpers |
| Cryptography & Secrets | CryptoKit, Keychain Services | Plaintext config files, UserDefaults secrets |
| Optional Future Sync | CloudKit (strictly opt-in, local-first preserved) | Custom backend servers |
| AI Processing | Apple Foundation Models (on-device first); opt-in external only with explicit user consent | Silent cloud telemetry / unconsented prompts |

**External Dependency Rule:** Zero external Swift Package or CocoaPods dependencies by default. Any proposed dependency requires documented justification, security/license review, and explicit user approval.

---

## 3. System Architecture

### 3.1 System Context Diagram

```mermaid
flowchart LR
    User["Single User (macOS)"] -->|"Interacts via SwiftUI / AppKit"| App["MONETA macOS App"]
    App -->|"Reads / Writes Encrypted Ledger"| SQLite["Local SwiftData / SQLite Store"]
    App -->|"Stores Future Authorized Tokens / Keys"| Keychain["macOS Keychain Services"]
    App -->|"Exports / Restores Verified Backups"| Backup["Local Backup Archive (FileManager + CryptoKit)"]
    UntrustedFiles["Untrusted Statement Files (CSV / PDF)"] -->|"Security-Scoped Access & Sandboxed Validation"| App
    App -->|"Optional On-Device Inference"| AFM["Apple Foundation Models"]
    App -.->|"Optional Future Sync (User Opt-In)"| CloudKit["Apple CloudKit Private DB"]
    App -.->|"Optional Future Regulated Open-Banking / Market Feeds"| ExternalFeeds["Authorized External APIs (Phase 7+)"]
```

### 3.2 Container & Component Architecture

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer (SwiftUI + AppKit + Swift Charts)"]
        AppShell["MonetaApp & NavigationSplitView Shell"]
        Features["Feature Modules (Dashboard, Accounts, Transactions, MoneyManagement, Wealth, Analytics, AIAssistant)"]
        DesignSystem["MonetaDesignSystem (Tokens, Formatters, Components)"]
    end

    subgraph Application["Application / Use-Case Layer"]
        UseCases["Application Coordinators & Use Cases"]
        DTOs["DTOs (Import Preview, Export Payload, AI Context)"]
    end

    subgraph Domain["Domain Layer (MonetaDomain - Pure Swift + Foundation Only)"]
        Entities["Domain Entities & Money Value Objects"]
        BoundedContexts["Bounded Context Services (Ledger, Transfer Pairing, Budget, Valuation)"]
        RepoProtocols["Repository & Service Protocols"]
    end

    subgraph Infrastructure["Data & Infrastructure Layer"]
        Persistence["MonetaPersistence (SwiftData @Model, VersionedSchema, Mappers, Repositories)"]
        Security["MonetaSecurity (Keychain, CryptoKit Checksums, Input Sanitizer, Privacy Logger)"]
        Services["MonetaServices (CSV/PDF Parsers, Backup/Restore, AI Adapter, Price Feed Adapter)"]
    end

    AppShell --> Features
    Features --> DesignSystem
    Features --> UseCases
    UseCases --> DTOs
    UseCases --> BoundedContexts
    UseCases --> RepoProtocols
    BoundedContexts --> Entities
    Persistence -.->|"Implements"| RepoProtocols
    Persistence --> Entities
    Services -.->|"Implements Service Protocols"| Domain
    Services --> Security
    Persistence --> Security
```

### 3.3 Complete Module Dependency Graph & Enforcement

```mermaid
flowchart TD
    App["MonetaApp (macOS 26.0 Composition Root)"] --> Features["Feature Targets (DashboardFeature, AccountsFeature, ...)"]
    App --> DesignSystem["MonetaDesignSystem"]
    App --> Domain["MonetaDomain (Pure Swift + Foundation)"]
    App --> Persistence["MonetaPersistence (Phase 2+)"]
    App --> Services["MonetaServices (Phase 2+)"]
    App --> Security["MonetaSecurity (Phase 2+)"]

    Features --> DesignSystem
    Features --> Domain

    DesignSystem --> Domain
    Persistence --> Domain
    Persistence --> Security
    Services --> Domain
    Services --> Security
```

#### Module Responsibilities
1. **`MonetaDomain` (Leaf Core):** Imports **only** `Foundation` (and Swift stdlib). Zero imports of `SwiftUI`, `SwiftData`, `AppKit`, `Charts`, or `CloudKit`. Owns all monetary arithmetic, business invariants, entity definitions, domain errors, and repository/service protocols.
2. **`MonetaSecurity` (Core Security — Phase 2+):** Imports `Foundation`, `CryptoKit`, `Security` (Keychain), `os` (Logger). Zero UI or SwiftData imports.
3. **`MonetaDesignSystem` (Shared UI — Phase 1+):** Imports `SwiftUI`, `Charts`, `Foundation`, and `MonetaDomain` (read-only formatting primitives when introduced). Zero persistence imports.
4. **`MonetaPersistence` (Data Access — Phase 2+):** Imports `SwiftData`, `Foundation`, `MonetaDomain`, `MonetaSecurity`. Owns `@Model` classes, `VersionedSchema`, `SchemaMigrationPlan`, mappers, and repository implementations.
5. **`MonetaServices` (External / File / AI Adapters — Phase 2+):** Imports `Foundation`, `PDFKit`/`UniformTypeIdentifiers` (as needed), `MonetaDomain`, `MonetaSecurity`. Never imports `SwiftUI` views or reaches directly into SQLite bypassing repositories.
6. **Feature Targets (`DashboardFeature`, `AccountsFeature`, `TransactionsFeature`, etc.):** Import `SwiftUI`, `Charts`, `MonetaDesignSystem`, and `MonetaDomain` interfaces. Receive dependencies via DI from `MonetaApp`. **Features declare no dependencies on each other or on `MonetaPersistence`.**
7. **`MonetaApp` (Composition Root):** Wires `AppEnvironment`, navigation, and (from Phase 2) `ModelContainer`, repositories, and security services together.

#### Compile-Time Guarantees vs. Review & Test-Enforced Rules

| Boundary Rule | Enforcement Mechanism | Category |
|---|---|---|
| `MonetaDomain` cannot import `MonetaPersistence`, `MonetaDesignSystem`, `MonetaServices`, or feature targets | Swift Package `Package.swift` target dependencies | **Compile-time guarantee** |
| Feature targets cannot access another feature's internal types or persistence `@Model` classes | Separate SwiftPM targets + Swift `internal` access control | **Compile-time guarantee** |
| Zero circular dependencies across modules | Swift Package Manager DAG resolution | **Compile-time guarantee** |
| `MonetaDomain` does not import system SDK frameworks (`SwiftUI`, `SwiftData`, `AppKit`) | Code review + automated static import scan (`rg`) | **Review / test convention** |
| Zero `Float` or `Double` in monetary calculations or exchange rates | Code review + static scan + type signatures | **Review / test convention** |
| No `print()` or unredacted sensitive data in `os.Logger` | Code review + static scan + security tests | **Review / test convention** |
| Phase-gate scope discipline (no premature Phase 2–7 modules in Phase 1) | Phase checklist review | **Governance convention** |

#### Lean Phased Module Rollout Strategy
While the complete module architecture is defined above, **modules are created only when their phase requires them**:
- **Phase 1:** `MonetaApp` shell (`macOS 26.0`, `NavigationSplitView`, DI, mock data) + `MonetaDesignSystem` (plus only minimal view/navigation contracts needed for the shell).
- **Phase 2:** `MonetaDomain` (ledger core), `MonetaPersistence` (`SchemaV1`), `MonetaSecurity`, `MonetaServices` (CSV/PDF import & backup), `AccountsFeature`, `TransactionsFeature`.
- **Phase 3–6:** `MoneyManagementFeature`, `WealthFeature`, `AnalyticsFeature`, `AIAssistantFeature` added incrementally in their designated phases.

---

## 4. Data-Flow Diagrams

### 4.1 Transaction Entry & Untrusted Statement Import Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as TransactionsFeature
    participant Importer as StatementImportService
    participant Security as MonetaSecurity
    participant Domain as LedgerDomainService
    participant Repo as TransactionRepository (SwiftData)

    User->>UI: Select CSV / PDF via NSOpenPanel
    UI->>Security: Validate size, UTType, security-scoped bookmark
    Security-->>Importer: Verified file stream
    Importer->>Importer: Parse untrusted rows into ImportCandidate DTOs
    Importer->>Repo: Query candidate window for fingerprint matches
    Importer->>Domain: Run DuplicateDetection & TransferMatch heuristics
    Domain-->>UI: Staged ImportPreview (New, Duplicate, Uncertain)
    User->>UI: Review, edit categories, confirm import
    UI->>Domain: Validate invariants (Currency, Decimal, Account state)
    Domain->>Repo: Commit atomic batch + ImportBatch provenance
    Repo-->>UI: Confirmed Ledger state refresh
```

### 4.2 AI Financial Assistant Query Flow (Phase 6)

```mermaid
sequenceDiagram
    actor User
    participant UI as AIAssistantFeature
    participant Gate as AIConsentAndRedactionGate
    participant Analytics as AnalyticsDomainService
    participant Model as AIProvider (Apple Foundation Models Default)

    User->>UI: Ask natural-language financial question
    UI->>Analytics: Compute deterministic verified facts (Decimal totals)
    Analytics-->>Gate: VerifiedFactsSummary (no raw account numbers/PII)
    Gate->>Gate: Check user consent policy & processing mode (On-Device vs Opt-In)
    Gate->>Model: Send minimized, redacted context + prompt
    Model-->>UI: Natural-language explanation / insights
    UI-->>User: Render response with distinct [Verified Fact] vs [AI Estimate / Suggestion] badges
```

---

## 5. Financial Domain Design & Invariants

### 5.1 Bounded Contexts & Boundary Rules

| Bounded Context | Primary Responsibility | Inbound Dependencies | Outbound Contracts |
|---|---|---|---|
| **Accounts** | Bank, cash, wallet, and credit-card metadata; opening balances; active/archived status | None (Domain root) | `AccountSnapshot`, balance computation from posted transactions |
| **Transactions** | Immutable ledger entries (income, expense, refund, adjustment, void/reversal), provenance, dedup hash | Accounts (account ID & currency) | Verified posted `LedgerEntry` stream |
| **Transfers** | Paired debit/credit movements between user-owned accounts | Accounts, Transactions | `TransferGroup` preventing income/expense double-counting |
| **Liabilities** | Credit card statement cycles, credit limits, bill settlements, loans/EMIs | Accounts, Transactions, Transfers | Net liability balance & settlement classification |
| **Budgets** | Category spending caps, rollover rules, savings goals, recurring schedules | Transactions (expenses/refunds only), Transfers excluded | Budget utilization & variance metrics |
| **Investments** | Holdings, securities, buy/sell/dividend/split lots, brokerage cash transfers | Accounts, Transfers | Cost basis, realized P&L, cashflow records |
| **Portfolio Valuation** | Point-in-time market price snapshots, XIRR/CAGR/TWR return metrics, asset allocation | Investments | Valuation snapshots strictly tagged separate from cashflows |
| **Analytics** | Cash flow statements, net worth time-series, category trends | Accounts, Transactions, Transfers, Liabilities, Portfolio Valuation | Read-only deterministic analytical projections |

**Cross-Context Information Rules:**
- **Transfers -> Budgets & Analytics:** A `TransferGroup` moves value between two owned accounts (`Asset -> Asset` or `Asset -> Liability`). It **never** enters income or expense totals in Budgets or Cash-Flow Analytics.
- **Credit Card Purchase vs. Payment:**
  - Purchase on Credit Card `CC1`: Recorded as an `Expense` on `CC1` (increases liability, enters category/budget spend at purchase date).
  - Bill Payment from Bank `B1` to `CC1`: Recorded as a `Transfer` (`B1` debit -> `CC1` credit). Excluded from expenses so purchases are never counted twice.
- **Refunds:** Linked (when known) to an expense category/original transaction so net category spending reflects true spend without erasing the original purchase record.
- **Investments:** Depositing `₹50,000` from `Bank A` to `Broker Cash` is a `Transfer`; buying equity uses `Broker Cash` (asset swap); market price rising from `₹50,000` to `₹56,000` is an `UnrealizedGain`, never `Income`.

### 5.2 Monetary Representation, Precision & Rounding Policy

- **Core Value Type (`Money`):**
  ```swift
  public struct Money: Hashable, Codable, Sendable {
      public let amount: Decimal
      public let currencyCode: String // ISO 4217, e.g., "INR"
  }
  ```
  *(Integer minor units, e.g. `Int64` paise, may be used only for explicitly scaled indexing or deterministic checksum serialization alongside currency minor-unit metadata—never via `Float` or `Double` conversions.)*

- **ISO 4217 Currency-Specific Minor-Unit Precision:**
  A deterministic `CurrencyRegistry` maps every supported ISO 4217 code to its official minor-unit exponent (`minorUnitDigits`):

  | ISO 4217 Code | Currency | Minor Unit | Minor-Unit Scale (`10^-n`) |
  |---|---|---|---|
  | `INR` *(default)* | Indian Rupee | Paise | `2` (`0.01`) |
  | `USD`, `EUR`, `GBP` | US Dollar / Euro / Pound | Cent / Penny | `2` (`0.01`) |
  | `JPY` | Japanese Yen | Yen (no minor unit) | `0` (`1`) |
  | `KWD`, `BHD` | Kuwaiti / Bahraini Dinar | Fils | `3` (`0.001`) |

- **No Silent Rounding or Arbitrary Truncation:**
  - Intermediate calculations (multi-item sums, rate multiplications, weighted cost basis, fee pro-rating) **must preserve full `Decimal` precision** until an explicit rounding boundary is reached.
  - Arbitrary precision caps or implicit rounding inside `Money` arithmetic operators are forbidden; every rounding step must declare its rationale, boundary, and `Decimal.RoundingMode`.

- **Explicit Rounding Modes & Documented Rounding Boundaries:**
  1. **Settlement / Posting Boundary:** When posting a transaction or finalizing a ledger amount in currency `C`, round to `C.minorUnitDigits` using `NSDecimalRound` with `.bankers` (half-to-even) by default—or `.plain` (half-away-from-zero) **only** where an explicit external rule (such as a specific bank statement or tax rule) requires it and is documented on that boundary.
  2. **Split / Allocation Boundary:** When splitting a total `T` across `N` categories or lots, round each share to `C.minorUnitDigits` (`.bankers`) and assign any deterministic remainder (`T - sum(shares)`) in minor units to the largest/first deterministic leg so `sum(shares) == T` strictly.
  3. **Tax, Fee & Interest Boundary:** Apply `NSDecimalRound` to `C.minorUnitDigits` per documented calculation rule at line-item settlement, preserving unrounded inputs in audit metadata if required for verification.
  4. **FX Conversion Boundary:** Multiply `source.amount * exchangeRate.rate` in full `Decimal` precision, then round the converted `Money` to `targetCurrency.minorUnitDigits` using `.bankers` at the conversion boundary.

- **Currency Safety:** Binary arithmetic (`+`, `-`, comparisons) between two `Money` values with different `currencyCode` values **must fail fast** at the domain boundary unless converted via an explicit `FXConversion`.

- **Exchange-Rate Precision, Provenance & Historical Preservation:**
  - **Representation:**
    ```swift
    public struct ExchangeRate: Hashable, Codable, Sendable {
        public let baseCurrencyCode: String
        public let quoteCurrencyCode: String
        public let rate: Decimal               // Full Decimal precision; never Float/Double
        public let effectiveAt: Date
        public let provenance: RateProvenance  // .manual, .bankStatement, .authorizedFeed
    }
    ```
  - **Rate Precision:** Exchange rates preserve full source `Decimal` precision (do not truncate rates to 2 decimal places; store exact supplied/quoted precision, typically 6+ fractional digits when provided by statements or feeds).
  - **Historical Preservation Rule:** Every settled multi-currency transaction and historical valuation snapshot **must store**:
    1. Its original native `Money` (`amount` + `currencyCode`),
    2. The applied `ExchangeRate` (rate, effective timestamp, provenance), and
    3. The converted reporting-currency `Money` snapshot recorded at that time.
  - **Immutability of History:** Updating today's spot exchange rates **must never** retroactively alter past settled transactions, historical monthly cash-flow totals, or historical net-worth snapshots. Live/latest rates apply only to current/unsettled valuations, clearly marked as current-rate valuations.

### 5.3 Enforcement of the 12 Financial Engineering Laws

1. **No `Float`/`Double`:** Enforced via code review, static lint/grep checks, and `Decimal`-only type signatures in `MonetaDomain`.
2. **Exact `Decimal` + ISO 4217 Precision:** All monetary amounts use `Money(amount: Decimal, currencyCode: String)` with scale from `CurrencyRegistry`; no silent rounding.
3. **Explicit Rounding Boundaries:** Intermediate `Decimal` math stays unrounded until documented settlement, split, tax/fee, or FX boundaries.
4. **INR Default + Explicit Currency Codes:** `INR` is the default initial currency (`en_IN` formatting in `MonetaDesignSystem`); every persisted entity stores `currencyCode` explicitly.
5. **Historical FX Preservation:** Settled multi-currency records preserve native amount, `Decimal` exchange rate with provenance, and converted snapshot without retroactive mutation.
6. **No Double-Counting Transfers:** Paired `transferGroupID` links outgoing and incoming legs; analytics and budget filters exclude `entryKind == .transfer`.
7. **Credit Card Payment Integrity:** Card repayments use `entryKind == .transfer` (or `liabilitySettlement` excluded from expense aggregates).
8. **Investment Cashflows vs. Gains/Losses:** `InvestmentTransactionKind` explicitly separates `.deposit`, `.withdrawal`, `.buy`, `.sell`, `.dividend`, `.interest`, `.fee`, `.tax` from `ValuationSnapshot` market gains.
9. **Provenance & Duplicate Detection:** Every transaction records `Provenance(source: .manual | .csvImport | .pdfImport | .recurringRule | .correction, importBatchID: UUID?, sourceLineNumber: Int?, fingerprint: String)`. Fingerprints use deterministic SHA-256 (`CryptoKit`) over canonicalized `(accountID, postedDateDay, signedMinorAmount, currencyCode, normalizedDescription/reference)` plus sequence disambiguator for legitimate identical same-day transactions.
10. **Auditable Corrections & History Preservation:** Editing a posted transaction past a lock/reconciliation boundary—or voiding any financial fact—creates a linked `AuditCorrection` / reversal entry (`reversesTransactionID` / `supersededByTransactionID`) rather than mutating historical truth silently.
11. **Non-Destructive Migrations & No Silent Deletion:** `VersionedSchema` + `SchemaMigrationPlan` tested before every schema bump; financial records are `archived` or `voided` with timestamp and reason, never silently deleted.
12. **Deterministic Calculations & Tests:** Pure domain functions inject `Calendar`/`TimeZone`/`Locale` explicitly and are verified by automated invariant tests.

---

## 6. Data & Persistence Architecture

### 6.1 Model Separation

| Layer | Type Family | Purpose | Mutability / Ownership |
|---|---|---|---|
| **Domain** | `Account`, `LedgerTransaction`, `Money`, `Budget`, `Holding` | Pure business rules & invariants | `struct` / `enum` (`Sendable`), owned by `MonetaDomain` |
| **Persistence** | `SDAccount`, `SDTransaction`, `SDCategory`, `SDImportBatch`, etc. | SQLite backing via SwiftData `@Model` | `final class` in `MonetaPersistence` only; mapped at repository boundaries |
| **DTO** | `CSVTransactionRowDTO`, `BackupArchiveDTO`, `AIContextDTO` | Untrusted import staging, export, AI context | `Codable, Sendable` value types |
| **Presentation** | `AccountRowViewModel`, `DashboardSummaryState` | Formatted display strings, UI selection state | `@MainActor @Observable` in Feature modules |

### 6.2 Conceptual Entity-Relationship Model

```mermaid
erDiagram
    SDAccount ||--o{ SDTransaction : "has"
    SDCategory ||--o{ SDTransaction : "categorizes"
    SDMerchant ||--o{ SDTransaction : "attributes"
    SDImportBatch ||--o{ SDTransaction : "originates"
    SDTransferGroup ||--o{ SDTransaction : "pairs"
    SDCategory ||--o{ SDBudget : "tracks"
    SDAccount ||--o{ SDInvestmentTransaction : "holds"
    SDSecurity ||--o{ SDInvestmentTransaction : "trades"
    SDSecurity ||--o{ SDPriceSnapshot : "values"
    SDAccount ||--o{ SDReconciliationCheckpoint : "locks"

    SDAccount {
        UUID id
        String name
        String accountType
        String currencyCode
        Decimal openingBalance
        Bool isArchived
        Date createdAt
    }

    SDTransaction {
        UUID id
        UUID accountID
        Date postedAt
        Decimal signedAmount
        String currencyCode
        String entryKind
        String status
        String provenanceSource
        String dedupFingerprint
        UUID transferGroupID
        UUID reversesTransactionID
    }

    SDImportBatch {
        UUID id
        String sourceType
        String fileChecksumSHA256
        String originalFilename
        Int importedCount
        Date importedAt
    }

    SDTransferGroup {
        UUID id
        UUID fromTransactionID
        UUID toTransactionID
        Date createdAt
    }
```

### 6.3 Database Strategy, Indexing & Safe Migrations

- **Engine:** SwiftData backed by SQLite stored inside the app's Application Support sandbox directory.
- **Indexing Strategy:** Index high-frequency lookup columns (`postedAt`, `accountID`, `dedupFingerprint`, `entryKind`, `transferGroupID`, `categoryID`) as supported in macOS 26 SwiftData `#Index` macros once persistence models are introduced in Phase 2.
- **Transactional Integrity:** Multi-leg operations (transfer creation, batch CSV import, reversal + replacement correction) execute within a single `ModelContext` save transaction; partial failures roll back cleanly.
- **Schema Evolution:**
  - Start at `MonetaSchemaV1: VersionedSchema` in Phase 2.
  - Every schema change increments `VersionedSchema` (`V2`, `V3`, ...) and appends a `MigrationStage` (`.lightweight` or `.custom`) in `MonetaMigrationPlan`.
  - Migration tests load serialized `.sqlite` fixture snapshots from prior versions and verify row counts, `Decimal` precision, and foreign-key/UUID integrity post-migration.
- **Backup & Recovery:**
  - Users can trigger local backup export via `NSSavePanel` (`FileManager`) writing a versioned backup bundle containing JSON/SQLite snapshot + `CryptoKit` SHA-256 manifest (and optional password-derived AES-GCM encryption via `CryptoKit`).
  - Restore validates manifest integrity and schema version before staging into a clean store and swapping atomically (never overwriting the active store in-place on unverified input).

---

## 7. Security Architecture & Threat Model

### 7.1 Defense-in-Depth & Security Boundaries

1. **App Sandbox Boundary:** MONETA runs inside the macOS App Sandbox with minimal entitlements (no arbitrary filesystem read/write; user-selected files via `NSOpenPanel`/`NSSavePanel` and security-scoped bookmarks only).
2. **Credential Boundary:** Bank passwords, UPI PINs, OTPs, and card PINs are **never collected, requested, or stored**. Future authorized API keys/tokens use `Keychain Services` (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` or stricter user-presence ACLs where appropriate).
3. **Untrusted Input Boundary:** CSV, PDF, and backup files are parsed in isolated worker tasks with strict file-size caps, MIME/UTType validation, formula/CSV-injection neutralization on export/display, and mandatory user preview prior to persistence.
4. **Logging Boundary:** Centralized `MonetaLogger` (`os.Logger`) marks all financial fields, account names, merchant strings, and file paths as `privacy: .private` (and prefers omitting sensitive values altogether in diagnostics).
5. **AI Boundary:** On-device `Apple Foundation Models` is the primary target for Phase 6. External AI transmission is blocked by default; if an optional external provider is ever introduced, it requires explicit per-action or documented opt-in consent, strict payload minimization (aggregated/anonymized summaries, never raw account IDs or credentials), and clear UI badges distinguishing `[Verified Data]` from `[AI Estimate]` / `[AI Recommendation]`.

### 7.2 Threat Model Summary

| ID | Asset / Boundary | Threat Scenario | Mitigation & Control | Verification |
|---|---|---|---|---|
| **T1** | Imported CSV/PDF statements | Maliciously crafted PDF/CSV triggers parser crash, memory exhaustion, or formula injection | File size cap, `UTType` check, bounded streaming parser, pure `PDFKit` read-only extraction, CSV formula prefix escaping on export, preview gate before commit | Fuzz/malformed-file unit tests in `MonetaSecurityTests` |
| **T2** | Application logs & crash diagnostics | Sensitive balances, merchants, or account numbers leak to Console.app or exported support logs | `os.Logger` privacy annotations, ban `print()`, structured error codes without raw financial payloads | Security grep check + log-redaction test |
| **T3** | Local SQLite store & backups | Unauthorized local tampering or corrupted restore overwrites valid ledger | App Sandbox data container isolation, FileVault reliance at OS level, CryptoKit SHA-256 manifest verification + optional AES-GCM encrypted backups, atomic restore swap | Backup/restore tamper-detection tests |
| **T4** | Ledger integrity | Silent deletion, floating-point drift, or transfer double-counting corrupts net worth | `Decimal` only, append-only reversals/audit corrections, `TransferGroup` exclusion invariants | Financial invariant test suite |
| **T5** | AI processing | Personal financial history exfiltrated to external LLM or user mistakes AI hallucination for bank fact | Local-first Foundation Models, explicit consent gate, data minimization, UI epistemic labels (`Fact` vs `Estimate`) | Consent-gate unit tests + UI badge checks |
| **T6** | Future external connectivity | Unofficial scraping or credential harvesting compromises user banking security | Strict policy ban on unofficial scraping and password/PIN/OTP storage; Keychain-only for authorized OAuth/API tokens | Architecture & PR security checklist |

---

## 8. Performance & Efficiency Strategy (Apple Silicon)

- **Concurrency Model:** Swift 6 structured concurrency. UI state lives on `@MainActor`; file parsing, SHA-256 deduplication, backup serialization, and heavy portfolio/analytics recalculations run off the main actor via Swift actors / SwiftData `ModelActor`.
- **Query Discipline:** Use targeted `FetchDescriptor` predicates and `fetchLimit`/`fetchOffset` pagination for large transaction ledgers (`10,000+` rows) instead of loading entire tables into SwiftUI views.
- **Incremental Updates:** Recompute affected account balances and monthly summaries incrementally or via scoped queries rather than full-database scans on every keystroke.
- **Measurement Rule:** Use `OSSignposter` and Xcode Instruments (Time Profiler, Allocations, SwiftData/SQLite trace) before introducing any in-memory cache. No speculative caching layers.

---

## 9. Testing & Quality Engineering Strategy

| Test Category | Target Layer / Module | Scope & Mandatory Coverage |
|---|---|---|
| **1. Unit Tests** | `MonetaDomain`, `MonetaServices`, `MonetaSecurity` | `Money` arithmetic, currency mismatch rejection, rounding, date-cycle boundaries, parser normalization |
| **2. Financial Invariant Tests** | `MonetaDomainTests` | Zero double-counting of transfers, credit card purchase vs. payment neutrality, investment cashflow vs. gain separation, reversal zero-sum invariants, deterministic replay |
| **3. Integration Tests** | `MonetaPersistenceTests` | Repository CRUD, atomic batch commits, rollback on error, deduplication across import batches |
| **4. Database Migration Tests** | `MonetaPersistenceTests` | `SchemaV1 -> Vn` migrations on real SQLite fixture files verifying zero data loss and preserved `Decimal` precision |
| **5. Security Tests** | `MonetaSecurityTests` | Malformed/oversized CSV & PDF rejection, checksum tampering detection, encryption/decryption roundtrip, no secret leakage |
| **6. UI Tests** | `MonetaUITests` | Primary navigation (`NavigationSplitView`), keyboard shortcuts, account/transaction entry flows, accessibility labels |
| **7. Performance Tests** | `MonetaPerformanceTests` | `XCTMetric` / `OSSignposter` benchmarks for 10k-transaction query latency and 5k-row CSV import throughput |

---

## 10. Observability, Maintainability & Upgradeability

- **Structured Logging:** `Logger(subsystem: "com.moneta.app", category: "...")` across `ledger`, `persistence`, `import`, `security`, `analytics`, `ai`.
- **Error Classification:** Typed domain/service errors (`MonetaError` conforming to `LocalizedError` and `Sendable`) separating user-recoverable validation errors from persistence/system faults.
- **Architecture Decision Records (ADRs):** Stored in `docs/adr/NNNN-short-title.md`. Mandatory for stack choices, schema designs, security changes, and inter-module contract changes.
- **Upgradeability Guarantees:**
  - Storage engine hidden behind repository protocols (`MonetaDomain` unaware of SwiftData).
  - External feeds & AI providers hidden behind adapter protocols (`PriceFeedProvider`, `FinancialInsightProvider`).
  - CloudKit remains an optional sync layer layered cleanly on top of local-first storage in Phase 7/8 without breaking offline-first operation.

---

## 11. Phased Development Roadmap (Phases 0–8)

### Phase 0 — Engineering Foundation
- **Objectives:** Establish engineering constitution, architecture blueprint, ADRs, GitHub templates, and verified project structure before writing application code.
- **Scope:** Governance docs (`AGENTS.md`, `GEMINI.md`, `MONETA_BLUEPRINT.md`), `ADR-0001` & `ADR-0002`, `.github` templates, proposed Xcode/SPM structure, and environment readiness verification. *Out of scope:* Swift app source code, SwiftData models, UI implementation.
- **Dependencies:** Repository access, verified Xcode/Swift/macOS SDK toolchain.
- **Deliverables:** `AGENTS.md`, `GEMINI.md`, `MONETA_BLUEPRINT.md`, `docs/adr/0001-...md`, `docs/adr/0002-...md`, `.github` issue & PR templates, proposed Xcode project & architecture blueprint, Phase 0 completion report.
- **Acceptance Criteria:** All governance and architectural documents are internally consistent, complete, and approved by the user before Phase 1 begins.
- **Testing Requirements:** Verification of local Xcode/Swift toolchain availability and repository cleanliness (`git status`, no unintended files).
- **Known Risks:** Prematurely coding UI or persistence before domain boundaries are approved; mitigated by strict Phase 0 stop-gate.

### Phase 1 — UI Foundation (Lean Scope)
- **Objectives:** Create the native macOS (`macOS 26.0`) Xcode project, foundational `MonetaDesignSystem`, application shell, explicit dependency injection/composition root, and navigable placeholder views driven exclusively by mock/in-memory data.
- **Scope:** Xcode project (`MONETA.xcodeproj`, deployment target `macOS 26.0`), `MonetaDesignSystem`, composition root/DI container, `NavigationSplitView` sidebar and navigation architecture, native light and dark appearance tokens, basic accessibility and keyboard navigation, mock/in-memory preview data. *Out of scope:* Transaction management logic, real financial persistence (`SwiftData` schemas), statement imports, investment calculations, AI integration, and bank connectivity.
- **Dependencies:** Phase 0 approval and bundle identifier confirmation.
- **Deliverables:** Compilable `macOS 26.0` app target, `MonetaDesignSystem` package, `NavigationSplitView` shell, mock data provider behind DI protocol, light/dark mode & keyboard navigation support.
- **Acceptance Criteria:** App builds with zero warnings under Swift 6 strict concurrency for `macOS 26.0`; sidebar navigation, keyboard shortcuts, VoiceOver labels, and light/dark appearance work natively; zero premature persistence or future-phase modules created.
- **Testing Requirements:** `MonetaDesignSystem` unit tests (display formatting/tokens) and `MonetaUITests` navigation, keyboard, and accessibility smoke tests.
- **Known Risks:** Prematurely pulling Phase 2 persistence/domain complexity into Phase 1 or coupling views directly to concrete mock types; mitigated by DI protocol boundaries and strict lean scope.

### Phase 2 — Financial Core
- **Objectives:** Implement the authoritative financial domain (`MonetaDomain`), SwiftData persistence (`MonetaPersistence` `SchemaV1`), accounts, transactions, transfers, credit card settlement integrity, provenance, and deterministic deduplication.
- **Scope:** `Money` value type (`Decimal` + currency code), Account & Transaction CRUD, Transfer pairing (`TransferGroup`), Credit card purchase vs. payment rules, Audit corrections/reversals, CSV/PDF statement import pipeline (initial supported bank/card profiles), local backup export/restore with CryptoKit verification. *Out of scope:* Budgets, investments, AI assistant.
- **Dependencies:** Phase 1 app shell; ADR for `Money` rounding/scale and `SchemaV1`.
- **Deliverables:** Tested `MonetaDomain` ledger engine, `MonetaPersistence` repositories + `SchemaV1`, `AccountsFeature`, `TransactionsFeature`, statement import preview/commit workflow, backup/restore service.
- **Acceptance Criteria:** Zero `Float`/`Double` in financial code; transfers and credit card payments never double-count expenses; duplicate imports flagged deterministically; backups verify via SHA-256 and restore cleanly.
- **Testing Requirements:** Comprehensive financial invariant test suite, repository integration tests, malformed CSV/PDF security tests, `SchemaV1` baseline fixture tests, 10k-row performance benchmark.
- **Known Risks:** PDF statement layout fragility across banks; mitigated by strict untrusted parser isolation, explicit bank profile adapters, and mandatory user preview before commit.

### Phase 3 — Money Management
- **Objectives:** Add budgeting, spending category rules, recurring transactions, bills/subscriptions tracking, and savings goals on top of the verified ledger core.
- **Scope:** `Budgets` bounded context, monthly category budgets, recurring schedule templates, upcoming bill reminders (local notifications optional), savings goal progress linked to designated accounts/allocations, `MoneyManagementFeature` UI. *Out of scope:* Investment portfolios, ML/AI forecasting.
- **Dependencies:** Phase 2 verified ledger, transfer exclusions, and `SchemaV2` migration plan.
- **Deliverables:** `Budget` and `RecurringRule` domain/persistence models, `SchemaV1 -> SchemaV2` migration, auto-categorization deterministic rules engine, Money Management views.
- **Acceptance Criteria:** Transfers and credit card repayments excluded from budget spend; recurring entries preserve provenance and require explicit confirmation or auditable auto-post rules; migration preserves 100% of Phase 2 data.
- **Testing Requirements:** Budget math & date-boundary unit tests, `SchemaV1 -> SchemaV2` SQLite migration tests, recurring generation idempotency tests.
- **Known Risks:** Timezone/month-end boundary bugs (e.g., 31st-of-month recurring rules); mitigated by injecting `Calendar` and explicit boundary test vectors.

### Phase 4 — Wealth Management
- **Objectives:** Build the Investments and Portfolio Valuation bounded contexts for stocks, mutual funds, ETFs, and other supported assets.
- **Scope:** `Investments` & `PortfolioValuation` contexts, security master records, buy/sell/dividend/bonus/split transactions, cost-basis tracking (FIFO/average cost clearly specified via ADR), manual/CSV holding & valuation entry, asset allocation, strict separation of cashflows from market gains/losses, `WealthFeature` UI. *Out of scope:* Live unapproved broker scraping or automated trade execution.
- **Dependencies:** Phase 2 Accounts/Transfers, Phase 3 schema baseline, ADR for cost-basis accounting method.
- **Deliverables:** Investment domain engine, `SchemaV3` migration, portfolio valuation & allocation views, investment transaction workflows.
- **Acceptance Criteria:** Depositing funds into brokerage is tracked as a transfer, never gain; unrealized and realized P&L reconcile exactly with lots and cashflows; multi-asset allocation totals 100% deterministically.
- **Testing Requirements:** Lot accounting, corporate action (split/dividend), XIRR/return invariant tests, `SchemaV2 -> SchemaV3` migration tests.
- **Known Risks:** Corporate actions and Indian mutual fund/equity lot rules (FIFO tax vs. weighted average); mitigated by explicit ADR and deterministic lot-engine unit tests.

### Phase 5 — Analytics
- **Objectives:** Deliver deep, deterministic visual analytics across spending, income trends, cash flow, net worth history, category breakdowns, and investment performance using Swift Charts.
- **Scope:** `Analytics` domain projection engine, `DashboardFeature` full aggregation & `AnalyticsFeature` interactive charts, time-range filtering, net worth historical snapshots, cash-flow waterfall/breakdown. *Out of scope:* Generative AI explanations (Phase 6).
- **Dependencies:** Phases 2–4 verified data models (`Transactions`, `Transfers`, `Liabilities`, `Investments`).
- **Deliverables:** Analytical projection services, Swift Charts dashboards, snapshot builder, exportable summary reports (CSV/PDF).
- **Acceptance Criteria:** Dashboard net worth equals `Total Assets - Total Liabilities` to exact `Decimal` precision; charts handle empty/sparse/multi-year datasets smoothly at 60+ fps on Apple Silicon.
- **Testing Requirements:** Analytics reconciliation tests (verifying chart totals match raw ledger sums), performance profiling via Instruments on multi-year datasets.
- **Known Risks:** Slow aggregate recomputation on main thread; mitigated by background actors and incremental net-worth snapshots.

### Phase 6 — AI Integration
- **Objectives:** Introduce a privacy-preserving AI Financial Assistant powered primarily by on-device Apple Foundation Models with strict user control and epistemic separation.
- **Scope:** `AIAssistantFeature`, `AIProvider` protocol, Apple Foundation Models adapter, deterministic fact-context builder, consent & redaction gate, UI badges separating verified ledger facts from AI estimates/recommendations. *Out of scope:* Unconsented cloud LLMs, autonomous financial mutations without user confirmation.
- **Dependencies:** Phase 5 Analytics deterministic query APIs; ADR for AI privacy & prompt-data minimization.
- **Deliverables:** Natural-language Q&A over verified summaries, spending explanation cards, opt-in configuration, audit trail of AI queries (local only).
- **Acceptance Criteria:** AI never mutates ledger records; numerical facts shown alongside AI prose originate from `MonetaDomain` deterministic queries, not model arithmetic; zero data leaves the device without explicit user opt-in.
- **Testing Requirements:** Consent-gate tests, context redaction/minimization tests, deterministic fact-injection tests, mock `AIProvider` UI tests.
- **Known Risks:** Model hallucinating numbers or conflating estimates with facts; mitigated by grounding numeric outputs in deterministic domain summaries and visual epistemic tags.

### Phase 7 — Financial Connectivity
- **Objectives:** Add strictly authorized, standards-compliant external connectivity—such as regulated account aggregator / open-banking APIs (where officially licensed/supported for individual use), authorized market price feeds, and optional CloudKit private sync.
- **Scope:** Adapter protocols for market quotes and authorized account feeds, Keychain credential lifecycle, explicit sync conflict resolution, optional CloudKit private database sync preserving local-first ownership. *Out of scope:* Unofficial scraping, storing bank passwords/PINs/OTPs.
- **Dependencies:** Phases 2–6 stable; security & threat model review; ADRs for sync conflict resolution and API provider selection.
- **Deliverables:** Authorized price-feed adapter, optional CloudKit sync coordinator, connectivity status & revocation UI.
- **Acceptance Criteria:** Offline mode remains 100% functional; sync or feed failures never corrupt local ledger; all credentials reside in Keychain and can be revoked cleanly.
- **Testing Requirements:** Sync conflict tests, offline fallback tests, Keychain lifecycle and token-revocation security tests, mock API contract tests.
- **Known Risks:** CloudKit merge conflicts on linked transfers/corrections; mitigated by immutable append-only ledger semantics and deterministic conflict rules.

### Phase 8 — Production Readiness
- **Objectives:** Harden MONETA for long-term daily personal reliability: security audit, full accessibility pass, crash/diagnostics hygiene, notarization/signing readiness, and performance tuning.
- **Scope:** End-to-end threat model review, VoiceOver & keyboard navigation audit, Instruments memory/CPU/SQLite profiling, hardened backup/disaster-recovery drills, release checklist, user documentation. *Out of scope:* Major new feature invention.
- **Dependencies:** Completion of Phases 1–7 (or targeted production subset approved by owner).
- **Deliverables:** Security & privacy audit report, accessibility audit checklist, performance benchmark report, signed/notarized macOS build configuration.
- **Acceptance Criteria:** Full test suite (unit, invariant, integration, migration, security, UI, performance) passes cleanly; zero compiler warnings; verified backup restore drill on real-scale dataset; zero sensitive data in logs.
- **Testing Requirements:** Full regression suite, clean-install + upgrade migration drills, memory leak & Instruments verification, VoiceOver audit.
- **Known Risks:** Subtle regression in migrations or UI focus management; mitigated by automated CI-style local verification gates.
