# CLAUDE.md — StaffHub (project level)

This repo (`staffhub-docs`) holds **cross-repo, project-level** documents: plans, decisions,
roadmap, proposal briefs, backlog. It contains no code.

Technical detail lives in each code repo's own `CLAUDE.md` and `openspec/` — **those win** over
anything here if they disagree, and code wins over both.

## The product

StaffHub is a workforce management system for a small milk tea shop with two branches,
**NVL** (Nguyễn Văn Luông) and **Tân Tạo**. Roles: Owner/Admin, Manager (branch-scoped), Employee.

## Repos

| Repo | What | Key docs |
|---|---|---|
| `staffhub-backend` | NestJS 11 + Prisma + PostgreSQL REST API (deployed on Railway) | `CLAUDE.md`, `openspec/project.md`, `openspec/specs/` |
| `staffhub-frontend` | Next.js 15 web app for **all** roles, mobile-first for staff screens | `CLAUDE.md`, `openspec/specs/` |
| `staffhub-docs` | this repo | `README.md` |

There is **no Zalo Mini App**. That plan was retired on 2026-08-30 (the old `staffhub-zmp` folder
is dead). Zalo is only an optional login identity; password login is primary.

## Team roles

Work is split across Claude conversations, one role each — Blaise (BA/PO), Ben (Backend/Architect), Pippo (Frontend/Designer), Quin (QA), Dom (DevOps/Release),
coordinating through this repo. Each conversation starts by reading its file in
[`roles/`](roles/README.md), which also defines who may edit which file.

## Where things go

- A change to one repo's behavior → an OpenSpec change **in that repo**
  (`/opsx:propose` → apply → archive). Its spec is the source of truth for that behavior.
- A feature that spans both repos → **two** OpenSpec changes (backend first, then frontend), each
  linking the other and the plan doc here.
- Plans, decisions, roadmap, briefs that feed several changes, backlog → **this repo**.
- Every brief here must be re-checked against the actual code before it becomes a proposal.
  Before auditing, run `git fetch`, confirm the local branch is up to date, and list unmerged
  remote branches (`git branch -r --no-merged origin/develop`) — work is often done on a branch
  that hasn't been merged yet.

## Current focus (2026-12-06)

Replace the manager's two Google Sheets (registration + scheduling/payroll) with StaffHub, then
run both in parallel for one month. Requirements by module: [`requirements/`](requirements/);
phases: [`roadmap.md`](roadmap.md); ticket states: [`board.md`](board.md) (the only place for status).
Original plan (2026-11-28): [`plans/2026-11-28-manager-sheet-parity.md`](plans/2026-11-28-manager-sheet-parity.md).

Confirmed decisions:
- **D1** Replace the sheets fully; one-month parallel run.
- **D2** No duty/role split. Branch template → fixed khung per day (NVL: Sáng 8–12, Trưa 12–16,
  Tối 16–21:30; Tân Tạo: 4 staggered khung) → assign from availability. One template serves every day of a
  branch; Tân Tạo's fixed weekend differences are adjusted by the manager on the generated week.
  Partial windows (`10-12`) are supported for availability and assignment.
- **D3** No employee check-in/out for now; the Manager corrects actual hours.
- **D4** OT approval, OT multiplier ≠ 1 and shift-revenue bonus are deferred.
- **D5** (2026-11-29, P2) Week lifecycle: Nháp/Đã chốt = `MasterShift.publishedAt` (`status` stays
  `ACTIVE`); staff see draft days/khung but no assignments until published; publish is one-way,
  published days are edited directly (audited, UI warns). Registration closes Sun 00:00 shop time
  before the week (`availabilityCloseHoursBefore = 24` from `weekStart`), staff only; Manager stays
  read-only on availability (on-behalf registration = B16). Closing a day/khung with assignments is
  rejected until they are removed. No backfill of existing shifts. Built as two backend PRs (P2a, P2b).
  Details: [`briefs/P2-weekly-schedule-lifecycle.md`](archive/briefs/P2-weekly-schedule-lifecycle.md).
- **D6** (2026-12-04, P2b-FE) Staff can always register part of a khung (Vào / Ra dropdowns, 30-minute
  steps); the per-branch `allowCustomAvailabilityTime` setting is removed (B20). Staff see a fixed
  deadline line ("hết Thứ 7 trước tuần làm"), no per-branch deadline API for now.
- **D7** (2026-12-05, P3) Schedule rules are warnings only (all "hard"/red, none block Chốt lịch; a
  short-staffed week may be published on purpose). Headcount/coverage checked minute by minute;
  max khung/day counted per branch; probation employee needs a non-probation colleague present the
  whole time ("nhân viên chính thức"; seniority preference skipped). No soft rules for now.
  NVL staffing follows QĐ-39 (Sáng 8h + 10h, Tối 16h + 18h, Sunday 2 + 1 from 12h at the latest), stored
  as khung `requiredHeadcount` + `CoverageRequirement` rows; QĐ-38 is now only a preference. A
  probation employee alone is red for both branches, message "(quản lý đứng kèm?)" (TT-13).
- **D8** (2026-12-05, supersedes the "staff see no assignments until published" part of D5 / P2 Q2)
  Staff see their own assignments as soon as the manager makes them, draft days included; draft ones
  are shown greyed with a "Nháp – có thể thay đổi" label. Staff may also see their colleagues'
  assignments in their own branches (team schedule, QĐ-26), draft included, once B17 scopes Employee
  reads to their branches (B24). Once a registration has an assignment, staff can no longer change or
  withdraw it: `409 ALREADY_ASSIGNED` ("Bạn đã được xếp ca này, liên hệ quản lý để đổi"); `PATCH
  /availability` accepts `null` for both times (back to whole khung). Backend B22, frontend B23.
- **D9** (2026-12-05) Staff leave requests stay simple: the employee only submits "xin nghỉ" for one of
  their shifts (reason optional); they do **not** pick a replacement. The manager/admin approves and finds
  the replacement (re-assigns on the week screen). Backend B36.
- **D10** (2026-12-06, B34) Limits for integer settings: max khung/day 1–10; people counts (định mức,
  max per khung, min per time window) 1–20; registration open/close offsets 0–168 hours; sort order 0–999.
  Enforced in the API (400, Vietnamese) and mirrored in the forms.

The sheets' `Quyết định` tab (QĐ-01…QĐ-38, TT-01…TT-11) is the field-tested requirement log;
proposals cite the QĐ they implement.

## Conventions that cross repos

- **Shift times are floating wall-clock times**: shop-local time (Asia/Ho_Chi_Minh) stored in the
  UTC components of a timestamp (`08:00` → `…T08:00:00.000Z`). Backend:
  `src/common/helpers/shift-time.helper.ts` (UTC getters/setters only, never `setHours`).
  Frontend: render with `getTime()` / `getUTCHours()` in `src/lib/utils/dateTimeHelpers.ts`,
  never `getHours()`.
- Authorization: backend CASL is the security boundary; frontend CASL is only a UI hint.
  Manager access is scoped with `$managedBranches`.
- User-facing copy is Vietnamese, warm and simple ("Vào ca", "Kết ca", "Tiền của bạn").
  Docs, code, prompts and file names stay in English.

## Writing docs here

- **Flow of a feature:** Huy ⇄ Blaise discuss until it is agreed (no files while clarifying) → Blaise
  updates `requirements/<module>.md` and splits it into tickets on `board.md` (a short brief in
  `briefs/` only when a ticket needs more than a few lines) → Ben/Pippo design (OpenSpec proposal,
  Huy approves) → build → Quin QA → Huy UAT → Done (change archived; done briefs move to `archive/briefs/`).
- Status lives **only** on `board.md`; briefs and backlog rows don't carry a status line.
- `requirements/` is written in Vietnamese (it is for Huy); everything else in this repo in English.
- Date-prefix plans and audits (`plans/YYYY-MM-DD-<topic>.md`).
- Closed docs go to `archive/` with a row in `archive/README.md`. Don't delete history.
