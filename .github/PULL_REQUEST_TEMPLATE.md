## Summary

<!-- Explain what this PR changes and why, in plain architectural terms. -->

## Linked Issue & Phase

- Closes / Relates to: `#`
- Roadmap Phase: <!-- e.g., Phase 1 — UI Foundation -->

## Affected Modules & Architectural Impact

- **Modules Touched:** <!-- e.g., MonetaDomain, MonetaPersistence, TransactionsFeature -->
- **Boundary / Dependency Impact:** <!-- Confirm MonetaDomain remains pure Swift + Foundation; no cross-feature internal coupling. -->
- **ADR Required / Updated:** <!-- Yes (link to docs/adr/...) / No -->

## Changes Made

- 

## Verification & Test Evidence

- Build command & result:
- Tests run (unit / invariant / integration / migration / UI / security):
- Compiler warnings check:

## Financial, Security & Engineering Checklist

- [ ] Inspected existing code and followed the 8-step workflow in `AGENTS.md`.
- [ ] **No `Float` or `Double`** used in any financial calculation, model, or test.
- [ ] Currency codes are stored explicitly (`INR` default supported).
- [ ] Transfers and credit card repayments are not double-counted as expenses.
- [ ] Financial history is preserved (auditable corrections/reversals; no silent deletions).
- [ ] No secrets, credentials, bank PINs/OTPs/passwords, or unredacted financial PII in code or logs.
- [ ] Untrusted inputs (CSV/PDF/files) are validated and staged before commit.
- [ ] SwiftData schema changes (if any) use `VersionedSchema` + `SchemaMigrationPlan` with migration tests.
- [ ] No compiler warnings were suppressed without documented justification.
- [ ] Reviewed full `git diff` prior to opening this PR.
