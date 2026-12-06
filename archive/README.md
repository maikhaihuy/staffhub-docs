# Archive — older Project docs (Aug–Sep 2026)

These were working docs in the claude.ai Project "staffhub" (path `claude/<file>`). Each was
re-checked against the code on 2026-11-28. Most are closed: the real record of what was built is
the archived OpenSpec change in the owning repo (`openspec/changes/archive/`). spec-01 and spec-04 were copied here in full (now in [`proposals/`](proposals/)); still-open fragments
of the others are tracked in [`../backlog.md`](../backlog.md).

Status legend: ✅ done · ♻️ superseded · ⛔ still open (see link) · 📜 history only

| Original doc | Date | Status | Where it lives now |
|---|---|---|---|
| `refactor-audit-2026-08-26.md` | 08-26 | 📜 | First audit of both repos. Every item is done except delivery receipts (B1) and end-of-day checkout (B2). |
| `openspec-proposals-backend.md` (G–P) | 09-03 | ✅ mostly | G, J, K, M, N, O, P archived in backend `openspec/changes/archive/` (`2026-09-03…`, `2026-09-04…`). H, I, L → B2, B1, B3. Doc-fix note → B7. |
| `openspec-proposals-frontend.md` (A–H) | 09-03 | ✅ mostly | A–E, G archived in frontend `openspec/changes/archive/` (`2026-08-26…` – `2026-09-03…`). F (`shipLogs`) blocked on B1. H → B8. |
| `frontend-feature-gap-2026-09-04.md` | 09-04 | ✅ | All 5 frontend proposals archived (`2026-09-04-build-profile-tab`, `2026-09-07-build-income-…`, `…-build-shift-history-tab`, `…-introduce-shiftblock-…`, `…-wire-task-completion-…`); all 3 backend companions archived (`2026-09-04-grant-employee-self-service-profile-update`, `2026-09-07-add-file-upload-infrastructure`, `2026-09-07-expose-employee-facing-earnings-summary`). |
| `openspec-proposal-payroll-bonus-overtime.md` | 09-03 | ♻️ / deferred | Assignment confirmation → replaced by P4 (TimeLog adjustment). OT + tam suất → B11 (decision D4). |
| `openspec-proposal-employee-availability-scheduling.md` | 09-03 | ♻️ | Wrong premise (assumed no `Availability` model); marked superseded on 09-07. |
| `backend-availability-scheduling-gap-2026-09-07.md` | 09-07 | ♻️ | Gaps 1–3 → `expose-manager-availability-view`; gap 4 (auto weekly generation) → P2 (manual bulk generate per week); gap 5 → spec-04. Its domain note (SubShift = duty subdivision, may overlap) no longer applies to the shop: decision D2, one SubShift per khung. |
| `openspec-proposal-expose-manager-availability-view.md` | 09-07 | ♻️ | Reorganized into spec-02 the same day. |
| `openspec-proposal-frontend-adapt-availability-scheduling.md` | 09-07 | ♻️ | Reorganized into spec-01 + spec-03 the same day. |
| `spec-01-fix-employee-availability-registration.md` | 09-07 | ✅ code, not merged | Frontend branch `feature/expose-manager-availability-view` (archived there as `2026-09-07-spec-01-…`). Copy kept in [`../proposals/spec-01-fix-employee-availability-registration.md`](proposals/spec-01-fix-employee-availability-registration.md). |
| `spec-02-expose-manager-availability-view.md` | 09-07 | ✅ code, not merged | Backend branch `feature/openspec-proposal-expose-manager-availability-view` (`dfc055f`); frontend side on `feature/expose-manager-availability-view`. Merge = M0 steps 1 and 4. |
| `spec-03-manager-availability-scheduling-ui.md` | 09-07 | ✅ code, not merged (interim) | Implemented on frontend branch `feature/expose-manager-availability-view` (`/availabilities` card list, OpenSpec change still open there). P2/P3-FE later turns it into the weekly grid. |
| `spec-04-availability-branch-membership-check.md` | 09-08 | ⛔ | [`../proposals/spec-04-availability-branch-membership-check.md`](proposals/spec-04-availability-branch-membership-check.md) — folded into P2. |
| `CLAUDE.md` (Project copy) | 08-26 | ♻️ | Described a separate Zalo Mini App repo (retired 08-30). Replaced by [`../CLAUDE.md`](../CLAUDE.md). |

## Moved here on 2026-12-06 (docs reorganisation)

Archived OpenSpec changes in the code repos still link the old paths (`staffhub-docs/briefs/…`,
`plans/…`, `proposals/…`); this table maps them.

| Old path | Now | Status |
|---|---|---|
| `briefs/P2-weekly-schedule-lifecycle.md` | [`briefs/P2-weekly-schedule-lifecycle.md`](briefs/P2-weekly-schedule-lifecycle.md) | ✅ P2a + P2b merged, archived |
| `briefs/P2-FE-manager-weekly-scheduling.md` | [`briefs/P2-FE-manager-weekly-scheduling.md`](briefs/P2-FE-manager-weekly-scheduling.md) | ✅ merged, archived |
| `briefs/P2b-FE-partial-windows.md` | [`briefs/P2b-FE-partial-windows.md`](briefs/P2b-FE-partial-windows.md) | ✅ merged, QA passed |
| `briefs/P3-schedule-rule-validation.md` | [`briefs/P3-schedule-rule-validation.md`](briefs/P3-schedule-rule-validation.md) | ✅ merged, archived |
| `plans/2026-11-28-manager-parity-proposals.md` | [`plans/2026-11-28-manager-parity-proposals.md`](plans/2026-11-28-manager-parity-proposals.md) | ♻️ P0–P3 done; P4–P6 now tickets on [`../board.md`](../board.md) |
| `proposals/spec-01-…`, `proposals/spec-04-…` | [`proposals/`](proposals/) | ✅ done (spec-04 in P2b) |
| `backlog.md` done rows | [`backlog-done.md`](backlog-done.md) | ✅ / closed |
