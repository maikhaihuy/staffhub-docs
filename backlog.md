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
| B9 | `/rosters` nav gated on subject `Roster` (no such permission) | frontend | Sep 2026 availability audit | ✅ done | Fixed by `branch-schedule-settings-ui`: `/shifts` → `master-shift-templates`, `/rosters` → `master-shifts`. `ShipLog` waits for B1. |
| B10 | `SubShift.maxAssignments` not enforced server-side | backend | Sep 2026 availability audit | open | Parity plan treats it as a warning (P3), not a hard block — close if that's accepted. |
| B11 | OT approval flow, OT multiplier ≠ 1, shift-revenue bonus (tam suất) | both | `openspec-proposal-payroll-bonus-overtime` (Sep 2026) | deferred | Parity decision D4: later. Discretionary bonus (`PayrollEntry.bonus`) already exists. |
| B12 | Retired `staffhub-zmp` folder still exists next to the repos | — | — | open | Archive or delete; nothing should be built there. |
| B13 | Frontend remote branch `feat/server-side-auth-…` (server-side session, 4 commits, not merged) | frontend | found 2026-11-28 | unknown | Decide: continue, merge or drop. |
| B14 | Writes (create/update/delete/generate) on scheduling subjects, `assignments`, `employees` and payroll bonus are not checked against the Manager's managed branches (only reads are scoped) | backend | found writing P1 design, 2026-11-28 | ✅ merged, archived | Change `scope-manager-writes-to-managed-branches`. Decisions: employee `branchIds` must all be managed; payroll bonus included. Do before the parallel run. |
| B15 | Nav entries `/availabilities` (`read availability`) and `/employees` (`read employees`) are gated on `read`, which the Employee role also holds, so Staff see Manager/Admin menu items (the pages' data is still row-scoped server-side) | frontend | found applying P1-FE, 2026-11-28 | ✅ done | Merged into frontend `develop` (`d50a207`), change `fix-staff-sees-manager-nav` not archived yet. |
| B16 | Manager registers availability on behalf of an employee | backend + frontend | P2 Q3, 2026-11-29 | deferred | Needs a branch-scoped Manager `create/update` grant on `availability`, a service path that skips the self check and the deadline, and an employee picker in the UI. Who did it is already traceable (`Availability.createdBy` + `AuditLog`). Not needed for the parallel run: the manager can assign anyone without a registration. |
| B17 | Employee role reads `SCHEDULING_SUBJECTS` of **all** branches (unconditioned grant in `prisma/seed.ts`) | backend | found writing P2 brief, 2026-11-29 | open | Scope to `$self` branches (`EmployeeBranch`). Low risk (no assignments in those payloads); do after P2. |
| B18 | Draft-visibility hardening after P2a: an Employee can still check in to a draft assignment by guessing its id, and sees their own draft assignment embedded in `GET /leave-requests` if a manager files leave against a draft day | backend | P2a design.md Risks, 2026-11-29 | open | No UI path to either today. Fix before check-in ships (with B5). |
| B19 | When `docs/remove-stale-openspec-changes` merges, B1–B3 proposals exist only in git history (backend commit before the removal) | docs | 2026-12-04 | open | Update B1–B3 "State" column to point at git history after the merge. |
