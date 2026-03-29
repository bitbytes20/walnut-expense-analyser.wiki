# Phase 8 Execution

Phase 8 delivers Walnut's settings layer and completes v1.0 release hardening: a full settings backend with encrypted backup/restore, security operations (change PIN, clear data, full reset), global keyboard shortcuts, and a comprehensive Settings UI covering preferences, security, backup, feature flags, and the danger zone.

## Status

Completed on `phase/8-settings-and-release-hardening` and merged into `release/1.0.0` via [#50](https://github.com/bitbytes20/walnut-expense-analyser/pull/50).

## Completed Waves

- Wave 1 (08-01): Settings backend — `AppConfig` key-value persistence with deep-merge, AES-256-GCM + scrypt encrypted backup/restore, settings and backup IPC handlers, TDD coverage
- Wave 2 (08-02): Security operations — `changePin` with current-PIN verification and audit logging, `clearTransactionsAndAudit`, `fullAppReset`, configurable idle lock timeout from `AppConfig`, `data-theme` CSS attribute selectors for light/dark override
- Wave 3 (08-03): Keyboard navigation — `handleGlobalShortcut` pure function exported for unit-testable global shortcuts, `useEffect`-based listener with cleanup, keyboard shortcut tests without mounting full App
- Wave 4 (08-04): Settings UI — complete Settings screen with segmented theme selector, expandable inline PIN-change card, custom pill toggle switches, feature flags, danger zone with focus-trapped confirmation modals

## Settings Screen Sections

| Section | Features |
|---|---|
| Preferences | Theme toggle (System / Light / Dark), idle lock timeout |
| Security | Change PIN inline form, PIN reveal toggle |
| Backup | Export encrypted backup, restore from file |
| Feature Flags | Developer toggles behind `AppConfig` |
| Danger Zone | Clear transactions, full app reset with confirmation modal |

## Delivery Tracking

- Epic: [#8](https://github.com/bitbytes20/walnut-expense-analyser/issues/8)
- PR: [#50](https://github.com/bitbytes20/walnut-expense-analyser/pull/50)
- Branch: `phase/8-settings-and-release-hardening`

## Requirements Covered

| ID | Requirement | Status |
|---|---|---|
| SETG-01 | Settings screen with preferences and security | Verified |
| SECU-03 | Change PIN with current-PIN verification | Verified |
| BACK-01 | Encrypted backup export | Verified |
| BACK-02 | Restore from encrypted backup | Verified |
| ACCS-01 | Keyboard navigation shortcuts | Verified |
| DNGR-01 | Clear transactions with confirmation | Verified |
| DNGR-02 | Full app reset with confirmation | Verified |

## Verification Artifacts

- [Plan 01 Summary](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-01-SUMMARY.md)
- [Plan 02 Summary](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-02-SUMMARY.md)
- [Plan 03 Summary](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-03-SUMMARY.md)
- [Plan 04 Summary](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-04-SUMMARY.md)

## Canonical Docs

- [Plan 01](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-01-PLAN.md)
- [Plan 02](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-02-PLAN.md)
- [Plan 03](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-03-PLAN.md)
- [Plan 04](https://github.com/bitbytes20/walnut-expense-analyser/blob/release/1.0.0/.planning/phases/08-settings-and-release-hardening/08-04-PLAN.md)
- [Roadmap](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/ROADMAP.md)
- [Delivery Model](https://github.com/bitbytes20/walnut-expense-analyser/blob/main/docs/DELIVERY.md)
