# Backlog — open items outside the Manager parity plan

Items still open from the older audits/proposals (Aug–Sep 2026), re-checked against code on
2026-11-28 (backend `develop` @ `bf2beaf`, frontend `develop` @ `28f630e`). The Manager parity
plan ([`plans/2026-11-28-manager-sheet-parity.md`](plans/2026-11-28-manager-sheet-parity.md)) has
priority; these come after it unless noted.

| # | Item | Repo | Source | State | Note |
|---|---|---|---|---|---|
| B1 | Delivery receipt + OCR + manager approval (`add-delivery-receipt-ocr-approval`) | backend | old backend proposal I | proposal.md only in `openspec/changes/` | Blocks "Tiền ship" + `shipLogs` page (old frontend F). Needs `design.md` (OCR provider, sync/async). Upload infra now exists. |
| B2 | End-of-day final-checkout reconciliation (`add-end-of-day-checkout-reconciliation`) | backend | old backend proposal H | proposal.md only | Low priority while employee check-in/out is not used (parity decision D3). |
| B3 | Unify shift/template CRUD base (`unify-shift-template-crud-base`) | backend | old backend proposal L | proposal.md only | Prerequisite (test coverage, old M) is done. Do **after** P1/P2 touch the same modules, not before. |
| B4 | Branch-scope Manager's `attendance-history`, `leave-requests`, `time-logs` grants | backend | Spec 2 non-goal | open | `time-logs` + `attendance-history` are pulled into P4. `leave-requests` stays here. |
| B5 | Check-in/out store a real instant (`new Date()`) instead of floating wall-clock time | backend | `fix-shift-generation-timezone` follow-up | open | Must be fixed before check-in ships. |
| B6 | Week-boundary math in `AvailabilityController` / unused `date.helper.ts` uses `setHours` | backend | `fix-shift-generation-timezone` follow-up | open | Do right after `expose-manager-availability-view` merges. |
| B7 | `openspec/project.md` still says password login is "being phased out in favor of Zalo" (lines ~119–120) and "onboarding before first Zalo login" (~150) | backend | old backend doc-fix note | open | One-line edits; stale context for every `/opsx:propose`. |
| B8 | Expired-session redirect clears `access_token` but leaves `refresh_token` cookie | frontend | old frontend proposal H | open | `src/middleware.ts` ~line 31, one-line fix. |
| B9 | `/rosters` nav gated on subject `Roster` (no such permission) | frontend | Sep 2026 availability audit | open | Still `Roster` on the availability branch too. Fix inside P2/P3-FE. (`/availabilities` page exists on that branch.) |
| B10 | `SubShift.maxAssignments` not enforced server-side | backend | Sep 2026 availability audit | open | Parity plan treats it as a warning (P3), not a hard block — close if that's accepted. |
| B11 | OT approval flow, OT multiplier ≠ 1, shift-revenue bonus (tam suất) | both | `openspec-proposal-payroll-bonus-overtime` (Sep 2026) | deferred | Parity decision D4: later. Discretionary bonus (`PayrollEntry.bonus`) already exists. |
| B12 | Retired `staffhub-zmp` folder still exists next to the repos | — | — | open | Archive or delete; nothing should be built there. |
| B13 | Frontend remote branch `feat/server-side-auth-…` (server-side session, 4 commits, not merged) | frontend | found 2026-11-28 | unknown | Decide: continue, merge or drop. |
| B14 | Create/update/delete of `master-shift-templates`, `sub-shift-templates`, `task-templates`, `master-shifts`, `sub-shifts`, `tasks`, `branch-schedule-configs` are not checked against the Manager's managed branches (only reads are scoped) — a Manager can edit another branch's rows by id | backend | found writing P1 design, 2026-11-28 | open | **Security, do before the parallel run.** Own change `scope-scheduling-writes-to-managed-branches`, right after P1. |
