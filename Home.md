# Walnut Expense Analyser Wiki

Walnut Expense Analyser is a Windows-first, local-first desktop personal finance app for importing bank statements and understanding spend with strong privacy and traceability.

## Start Here

- [Product Overview](Product-Overview)
- [PRD](PRD)
- [Architecture](Architecture)
- [Roadmap and Phases](Roadmap-and-Phases)
- [Phase 1 Execution](Phase-1-Execution)
- [Phase 2 Execution](Phase-2-Execution)
- [Phase 3 Execution](Phase-3-Execution)
- [Phase 4 Execution](Phase-4-Execution)
- [Phase 5 Execution](Phase-5-Execution)
- [Phase 6 Execution](Phase-6-Execution)
- [Phase 7 Execution](Phase-7-Execution)
- [UI Polish Enhancements](UI-Polish-Enhancements)

## Current Status

- Phases 1-6 complete and merged into release/1.0.0
- Phase 7 complete and in PR review on [#49](https://github.com/bitbytes20/walnut-expense-analyser/pull/49)
- Phase 7 delivers the audit event ledger, transaction-edit auditing, redacted diagnostics export, global Audit Log workspace, and Settings screen
- Phase 8 (Settings and Release Hardening) is next

## Phase 7 Highlights

- Every meaningful action (security events, transaction edits, imports, review resolutions) now writes an atomic row to `audit_events`
- The Audit Log screen shows a filterable chronological feed by category: Security / Review / Edits / Import / Settings
- Diagnostics bundles can be exported as redacted (safe to share) or full (local use only) from the Settings screen
- Crash logs are silently retained at `{userData}/logs/walnut.log` and the path is disclosed in Settings
- Review Queue detail panel now shows per-issue-type plain-English explanations and scoped action sets

## Canonical Docs in Repo

- [PRD](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/PRD.md)
- [Architecture](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ROADMAP.md)
- [Delivery Model](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/DELIVERY.md)
- [Internal Planning Artifacts](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/ROADMAP.md)
