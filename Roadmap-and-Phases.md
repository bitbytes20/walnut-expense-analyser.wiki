# Roadmap and Phases

The roadmap is organized into three releases: Foundation, Core, and Smart.

Phase epics are tracked in GitHub Issues, with wave stories created after each phase is planned.

## Current Delivery Snapshot

| Phase | Name | Status | Epic | PR |
|---|---|---|---|---|
| 1 | Product Shell and Security | Merged | [#1](https://github.com/bitbytes20/walnut-expense-analyser/issues/1) | [#17](https://github.com/bitbytes20/walnut-expense-analyser/pull/17) |
| 2 | Statement Import Pipeline | Merged | [#2](https://github.com/bitbytes20/walnut-expense-analyser/issues/2) | [#21](https://github.com/bitbytes20/walnut-expense-analyser/pull/21) |
| 3 | Review Queue and Import History | Merged | [#3](https://github.com/bitbytes20/walnut-expense-analyser/issues/3) | [#26](https://github.com/bitbytes20/walnut-expense-analyser/pull/26) |
| 4 | Transaction Ledger and Search | Merged | [#4](https://github.com/bitbytes20/walnut-expense-analyser/issues/4) | [#33](https://github.com/bitbytes20/walnut-expense-analyser/pull/33) |
| 5 | Categories and Rules | Merged | [#5](https://github.com/bitbytes20/walnut-expense-analyser/issues/5) | [#40](https://github.com/bitbytes20/walnut-expense-analyser/pull/40) |
| 6 | Dashboard Analytics | Merged | [#6](https://github.com/bitbytes20/walnut-expense-analyser/issues/6) | [#45](https://github.com/bitbytes20/walnut-expense-analyser/pull/45) |
| 7 | Audit and Diagnostics | Merged | [#7](https://github.com/bitbytes20/walnut-expense-analyser/issues/7) | [#49](https://github.com/bitbytes20/walnut-expense-analyser/pull/49) |
| 8 | Settings and Release Hardening | Merged | [#8](https://github.com/bitbytes20/walnut-expense-analyser/issues/8) | [#50](https://github.com/bitbytes20/walnut-expense-analyser/pull/50) |
| 9 | Workflow Polish | Upcoming | [#9](https://github.com/bitbytes20/walnut-expense-analyser/issues/9) | — |
| 10 | Rule System Expansion | Upcoming | [#10](https://github.com/bitbytes20/walnut-expense-analyser/issues/10) | — |
| 11 | Budgeting Foundations | Upcoming | [#11](https://github.com/bitbytes20/walnut-expense-analyser/issues/11) | — |

## Foundation Release Phases (v1.0 — Complete)

All 8 phases shipped in v1.0 (Release 1: Foundation) and merged into `release/1.0.0` on 2026-03-29.

- **Phase 1**: Product Shell and Security — onboarding, PIN lock, recovery key, multi-profile
- **Phase 2**: Statement Import Pipeline — ICICI XLS parsing, staging, duplicate detection, batch commit
- **Phase 3**: Review Queue and Import History — review inbox, bulk resolve, import history
- **Phase 4**: Transaction Ledger and Search — full ledger, filtering, inline edit, rule suggestions
- **Phase 5**: Categories and Rules — protected taxonomy, user categories, automation rules
- **Phase 6**: Dashboard Analytics — snapshot aggregation, recurring detection, period comparison, drill-down
- **Phase 7**: Audit and Diagnostics — event ledger, diagnostics export, Audit Log screen, Settings screen
- **Phase 8**: Settings and Release Hardening — settings backend, encrypted backup, security operations, keyboard shortcuts, full Settings UI

## Core Release Phases (v2.0 — Planned)

- **Phase 9**: Workflow Polish — review throughput, search ergonomics, import troubleshooting speed
- **Phase 10**: Rule System Expansion — richer rule authoring, merge safety, category/rule maintenance
- **Phase 11**: Budgeting Foundations — budget models, category targets, variance reporting

## Smart Release Phases (v3.0 — Planned)

- **Phase 12**: AI Summaries — ephemeral dashboard summaries behind owner-controlled feature flags
- **Phase 13**: Expansion Architecture — additional banks, sync planning, shared-domain extraction

## Canonical Docs

- [Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ROADMAP.md)
- [Delivery Model](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/DELIVERY.md)
- [Internal Planning Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/ROADMAP.md)
