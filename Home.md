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
- [Phase 8 Execution](Phase-8-Execution)
- [Phase 9 Execution](Phase-9-Execution)
- [Phase 10 Execution](Phase-10-Execution)

## Current Status

**v1.0 (Release 1: Foundation) is complete.** All 8 phases merged into `release/1.0.0` on 2026-03-29.

**v2.0 (Release 2: Core) is in progress.** 49 requirements across 6 phases (9–14), tracked on [milestone v2.0 Release 2: Core](https://github.com/bitbytes20/walnut-expense-analyser/milestone/2) due 2026-04-05.

- 30 execution waves shipped across 8 phases in v1.0
- Full import-to-insight loop working end-to-end
- Phases 9 and 10 complete — PRs [#56](https://github.com/bitbytes20/walnut-expense-analyser/pull/56) and [#57](https://github.com/bitbytes20/walnut-expense-analyser/pull/57) pending merge into release/1.1.0
- Next: Phase 11 — Budgeting Foundations

## v2.0 Scope (Phases 9–14)

| Phase | Name | Key Capabilities | Requirements | Status |
|-------|------|-----------------|--------------|--------|
| 9 | Workflow Polish | Batch categorize, bulk review queue, import retry, filter presets | WORKFLOW-01–09 | ✓ Complete |
| 10 | Rule System Expansion | AND conditions, regex, category rename/merge/archive, rule export/import | RULES-01–11 | ✓ Complete |
| 11 | Budgeting Foundations | Monthly targets, budget vs actual, over-budget alerts, rollover | BUDGET-01–05 | Upcoming |
| 12 | AI Insights | Claude API or Ollama, owner-triggered insights card | AI-01–04 | Upcoming |
| 13 | Family Members | Multi-member profiles, Family Dashboard, shared taxonomy | FAMILY-01–09 | Upcoming |
| 14 | WanderLog | Named expense contexts for trips/events, scoped dashboards | WLOG-01–11 | Upcoming |

## v1.0 Highlights by Phase

- **Phase 1** — app shell, PIN lock, onboarding, multi-profile, recovery key
- **Phase 2** — ICICI XLS import, duplicate blocking, batch commit
- **Phase 3** — review queue, import history, restore flow
- **Phase 4** — transaction ledger, search, inline edit, rule suggestions
- **Phase 5** — protected taxonomy, user categories, deterministic rule engine
- **Phase 6** — snapshot aggregates, recurring detection, period comparison, dashboard drill-down
- **Phase 7** — `audit_events` ledger, transaction-edit auditing, redacted diagnostics export, Audit Log screen
- **Phase 8** — settings backend, encrypted backup/restore, change PIN, full reset, keyboard shortcuts, complete Settings UI

## Canonical Docs in Repo

- [PRD](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/PRD.md)
- [Architecture](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ROADMAP.md)
- [Delivery Model](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/DELIVERY.md)
- [Internal Planning Artifacts](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/ROADMAP.md)
- [v2.0 Requirements](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/REQUIREMENTS.md)
