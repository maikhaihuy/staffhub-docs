# staffhub-docs

Project-level documents for StaffHub. Code lives in `staffhub-backend` and `staffhub-frontend`;
read [`CLAUDE.md`](CLAUDE.md) first for how the pieces fit together.

## Index

| Path | What |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Project context, repos, decisions D1–D4, cross-repo conventions |
| [`plans/2026-11-28-manager-sheet-parity.md`](plans/2026-11-28-manager-sheet-parity.md) | Replace the Google Sheets for the Manager role: domain mapping, milestones M0–M5, migration + parallel run |
| [`plans/2026-11-28-manager-parity-proposals.md`](plans/2026-11-28-manager-parity-proposals.md) | Proposal briefs P0–P6 in build order — inputs for `/opsx:propose` |
| [`proposals/`](proposals/) | Full specs not yet turned into an OpenSpec change (spec-01, spec-04) |
| [`backlog.md`](backlog.md) | Open items outside the current plan |
| [`archive/`](archive/) | Index of older (Aug–Sep 2026) docs with their final status |

## Status (2026-12-06, 13:00)

| Item | State |
|---|---|
| P0 `fix-shift-generation-timezone` (backend) | ✅ merged into `develop` (`3e95524`) |
| spec-02 `expose-manager-availability-view` (backend) | ✅ merged into `develop` (`d758d12`) |
| P0b spec-01 + spec-03 (frontend) | ✅ merged into `develop` (`d9f9ca3`) |
| P1 `add-branch-staffing-requirements` (backend) | ✅ merged into `develop` (`101b1d5`) |
| B14 `scope-manager-writes-to-managed-branches` (backend, security) | ✅ merged into `develop`, archived |
| P1-FE `branch-schedule-settings-ui` (frontend) | ✅ merged into `develop` (`fbbc569`), archived as `2026-11-29-branch-schedule-settings-ui` |
| P2a `weekly-schedule-lifecycle` (backend, Ben) | ✅ merged (`658ec51`), archived (`8364daa`) — no QA report yet. Brief: [`briefs/P2-weekly-schedule-lifecycle.md`](briefs/P2-weekly-schedule-lifecycle.md) |
| P2b `availability-deadline-and-planned-window` (backend, Ben) | ✅ merged (`9852aec`, review fixes `081e62a`), archived (`2dc7e48`) — no QA report yet. API changes → FE brief P2b-FE |
| P2-FE `manager-weekly-scheduling` (frontend, Pippo) | ✅ done — merged (`c05f7f6`, fixes `ac03e4f`, `2004926`), task 6.4 passed ([`qa/2026-12-05-issue-46-retest.md`](qa/2026-12-05-issue-46-retest.md)); archived (`9751481`). Brief: [`briefs/P2-FE-manager-weekly-scheduling.md`](briefs/P2-FE-manager-weekly-scheduling.md) |
| frontend #46 khung in wrong rows on "Đăng ký ca" (change `fix-availability-khung-rows`, Pippo) | ✅ done — merged (`867c66b`, `9345e33`), QA retest passed; archived (`9ee7644`) |
| B15 staff see manager nav (frontend) | ✅ merged, archived (`cf133df`), QA passed ([`qa/2026-12-04-b15-staff-nav.md`](qa/2026-12-04-b15-staff-nav.md)) |
| `remove-stale-openspec-changes` (backend) | ✅ merged (`f2b1237`) |
| P2b-FE `partial-availability-windows` (frontend, Pippo) | ✅ QA passed ([`qa/2026-12-05-partial-availability-windows.md`](qa/2026-12-05-partial-availability-windows.md), re-check 2026-12-06) — archive pending. Brief: [`briefs/P2b-FE-partial-windows.md`](briefs/P2b-FE-partial-windows.md) |
| Ops: platform decided (Dom, D-ops-1) | 📝 not deployed yet — first plan pending in `ops/plans/` |
| P3 `schedule-rule-validation` (backend, Ben) | ✅ merged (PR #72, `dcefbc2`, `e065e70`), archived (`0a1f6fc`) — no QA report yet. Brief: [`briefs/P3-schedule-rule-validation.md`](briefs/P3-schedule-rule-validation.md) |
| P3-FE `schedule-warnings` (frontend, Pippo) | ✅ brief [`briefs/P3-FE-schedule-warnings.md`](briefs/P3-FE-schedule-warnings.md) ready — Pippo can start |
| B20 + B22 `staff-draft-visibility-and-registration-lock` (backend, Ben) | ✅ merged (PR #73, `428f777`, `be31283`), archived (`fde90cd`) — re-seed needed; ship with/just before B23 |
| B23 staff draft label (frontend, Pippo) | ✅ brief [`briefs/B23-FE-staff-draft-label.md`](briefs/B23-FE-staff-draft-label.md) ready — #76 (`publishedAt` on assignments) merged `8a80e0c`; Pippo can start |
| B29 staff bottom tab bar (frontend, Pippo) | ✅ brief [`briefs/B29-FE-staff-bottom-tabs.md`](briefs/B29-FE-staff-bottom-tabs.md) ready — after #36; needs backend B32 first |
| Backend review 2026-12-05 (Blaise) | ⚠️ B30–B32 security/privacy holes found — B30 + B31 before the parallel run |
| Employee permission hardening `harden-employee-permissions` (backend, Ben: B30, B31, B32, B36 status) | ✅ merged (`d684e30`) — not archived, not QA-tested; re-seed needed |
| `docs/link-staffhub-docs` (backend) | ✅ merged (`ee82638`, `213b18f`) |
| Frontend fixes #36 nav (`fix-mobile-navigation`), #37 max-khung message, #38 English strings, #39 icon buttons | ✅ merged; #36–#38 QA passed ([`qa/2026-12-06-prs-52-53-54-and-p2b.md`](qa/2026-12-06-prs-52-53-54-and-p2b.md)), #39 not QA-tested; none archived yet |
| B21 Vietnamese toasts and form messages (frontend) | ✅ merged (`a4bbd80`, `adb7ed9`) — not archived, not QA-tested |
| P4–P6 | not started |
