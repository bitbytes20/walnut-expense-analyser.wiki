# Roadmap and Phases

The roadmap is organized into three releases: Foundation, Core, and Smart.

Phase epics are tracked in GitHub Issues, with wave stories created after each phase is planned.

## Current Delivery Snapshot

| Phase | Name | Release | Status | Epic | PR |
|---|---|---|---|---|---|
| 1 | Product Shell and Security | v1.0 | Merged | [#1](https://github.com/bitbytes20/walnut-expense-analyser/issues/1) | [#17](https://github.com/bitbytes20/walnut-expense-analyser/pull/17) |
| 2 | Statement Import Pipeline | v1.0 | Merged | [#2](https://github.com/bitbytes20/walnut-expense-analyser/issues/2) | [#21](https://github.com/bitbytes20/walnut-expense-analyser/pull/21) |
| 3 | Review Queue and Import History | v1.0 | Merged | [#3](https://github.com/bitbytes20/walnut-expense-analyser/issues/3) | [#26](https://github.com/bitbytes20/walnut-expense-analyser/pull/26) |
| 4 | Transaction Ledger and Search | v1.0 | Merged | [#4](https://github.com/bitbytes20/walnut-expense-analyser/issues/4) | [#33](https://github.com/bitbytes20/walnut-expense-analyser/pull/33) |
| 5 | Categories and Rules | v1.0 | Merged | [#5](https://github.com/bitbytes20/walnut-expense-analyser/issues/5) | [#40](https://github.com/bitbytes20/walnut-expense-analyser/pull/40) |
| 6 | Dashboard Analytics | v1.0 | Merged | [#6](https://github.com/bitbytes20/walnut-expense-analyser/issues/6) | [#45](https://github.com/bitbytes20/walnut-expense-analyser/pull/45) |
| 7 | Audit and Diagnostics | v1.0 | Merged | [#7](https://github.com/bitbytes20/walnut-expense-analyser/issues/7) | [#49](https://github.com/bitbytes20/walnut-expense-analyser/pull/49) |
| 8 | Settings and Release Hardening | v1.0 | Merged | [#8](https://github.com/bitbytes20/walnut-expense-analyser/issues/8) | [#50](https://github.com/bitbytes20/walnut-expense-analyser/pull/50) |
| 9 | Workflow Polish | v2.0 | In Review | [#9](https://github.com/bitbytes20/walnut-expense-analyser/issues/9) | [#56](https://github.com/bitbytes20/walnut-expense-analyser/pull/56) |
| 10 | Rule System Expansion | v2.0 | In Review | [#10](https://github.com/bitbytes20/walnut-expense-analyser/issues/10) | [#57](https://github.com/bitbytes20/walnut-expense-analyser/pull/57) |
| 11 | Budgeting Foundations | v2.0 | Upcoming | [#11](https://github.com/bitbytes20/walnut-expense-analyser/issues/11) | — |
| 12 | AI Insights | v2.0 | Upcoming | [#12](https://github.com/bitbytes20/walnut-expense-analyser/issues/12) | — |
| 13 | Family Members | v2.0 | Upcoming | [#13](https://github.com/bitbytes20/walnut-expense-analyser/issues/13) | — |
| 14 | WanderLog | v2.0 | Upcoming | [#51](https://github.com/bitbytes20/walnut-expense-analyser/issues/51) | — |
| 15 | AI Summaries | v3.0 | Backlog | [#52](https://github.com/bitbytes20/walnut-expense-analyser/issues/52) | — |
| 16 | Expansion Architecture | v3.0 | Backlog | [#53](https://github.com/bitbytes20/walnut-expense-analyser/issues/53) | — |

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

## Core Release Phases (v2.0 — Planned, 49 requirements)

GitHub Milestone: [v2.0 Release 2: Core](https://github.com/bitbytes20/walnut-expense-analyser/milestone/2) — due 2026-04-05

- **Phase 9**: Workflow Polish — multi-select batch operations, keyboard shortcuts for review queue, structured import error messages, saved filter presets *(WORKFLOW-01–09)*
- **Phase 10**: Rule System Expansion — contains/starts-with/ends-with/amount-range operators, multi-condition AND rules, rule ordering, category rename/merge/archive safety, regex (opt-in), rule export/import with conflict detection, auto-apply at import *(RULES-01–11)*
- **Phase 11**: Budgeting Foundations — monthly category targets, "same for all months" shortcut, color-coded budget vs actual view, over-budget indicators, optional rollover *(BUDGET-01–05)*
- **Phase 12**: AI Insights — configurable AI provider (Claude API or local Ollama), owner-triggered insights card with spend narrative + anomaly callouts + budget health + suggestions, explicit consent before cloud data egress *(AI-01–04)*
- **Phase 13**: Family Members — owner-managed member profiles, per-member ICICI imports, Family Dashboard with aggregate/per-member/budget views and activity feed, shared category taxonomy *(FAMILY-01–09)*
- **Phase 14**: WanderLog — custom expense-tracking contexts (trips, events, projects) with optional date range + budget, multi-path transaction assignment (manual/bulk/import-time/rule), multi-WanderLog overlap, scoped dashboard, WanderLog-scoped annotations *(WLOG-01–11)*

**Phase dependency order:** 9 → 10 → 11 → 12 and 13 (both need budget data) → 14 (needs family + multi-select from Phase 9)

## Smart Release Phases (v3.0 — Planned)

- **Phase 15**: AI Summaries — ephemeral dashboard summaries behind owner-controlled feature flags
- **Phase 16**: Expansion Architecture — additional banks, sync planning, shared-domain extraction

## Canonical Docs

- [Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ROADMAP.md)
- [Delivery Model](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/DELIVERY.md)
- [Internal Planning Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/ROADMAP.md)
- [v2.0 Requirements](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/.planning/REQUIREMENTS.md)
