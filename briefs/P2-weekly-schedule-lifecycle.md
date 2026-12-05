# P2 Weekly schedule lifecycle

Status: ready (all open questions answered by Huy 2026-11-29) — next: Ben, P2a
Repo(s): backend, **two PRs**: P2a then P2b (frontend follows in P2/P3-FE `manager-weekly-scheduling-ui`)
Owner: Ben · Source: [`plans/2026-11-28-manager-parity-proposals.md`](../plans/2026-11-28-manager-parity-proposals.md) § P2

## Why

Every week the manager runs the same loop in the sheet: **"mở đăng ký tuần dd/mm"** (QĐ-37) →
staff register `x` / `10-12` until **end of Saturday** (QĐ-19) → manager builds the plan on
Sunday and marks it **Đã chốt**; staff see only Đã chốt days (QĐ-26, QĐ-30). Whole days can be
**Đóng cửa** and single khung **Nghỉ** (QĐ-08, QĐ-34). StaffHub today can only generate one day
from one template per call, has no draft/published state, no closed flags, no registration
deadline and no planned partial window on an assignment — so the manager cannot run the week.

## Code check (2026-11-29, `staffhub-backend` `origin/develop` @ `fc119ce`)

Unmerged remote branches (`add-branch-staffing-requirements`, `claude-subagents`,
`expose-employee-facing-earnings-summary`, `scope-manager-writes-to-managed-branches`) are already
in `develop` (squash merges) — nothing P2-related is pending elsewhere. P0, spec-02, P1 and B14
are on `develop`.

| Need | What exists | Gap |
|---|---|---|
| Generate a week | `POST /master-shifts/generate { masterShiftTemplateId, workDate }` — one day, `status = ACTIVE`, copies `requiredHeadcount`; a second call for the same day fails on `@@unique([branchId, workDate, title])` | bulk, idempotent week endpoint |
| Nháp / Đã chốt | `MasterShift.status: ShiftStatus` (`DRAFT/ACTIVE/INACTIVE/ARCHIVED`) exists but nothing sets or reads `DRAFT` | publish state (Q1) |
| Staff see only Đã chốt | Employee reads **all** `SCHEDULING_SUBJECTS` unconditioned (`prisma/seed.ts`); `masterShiftInclude` has no assignments; Employee `assignments` read is `$self` | hide unpublished assignments (Q2) |
| Đóng cửa / Nghỉ | — | `isClosed` on MasterShift and SubShift |
| Registration deadline | `BranchScheduleConfig.availabilityCloseHoursBefore` / `availabilityOpenDaysBefore` stored, **never read** in `src/` | enforce (Q3) |
| Branch membership on register | `AvailabilityService.create()` checks self + SubShift exists, **no branch check** (spec-04 still open) | add check |
| Partial window on assignment | `Assignment` has only `actualStart/EndTime`; `AvailabilityService.validateCustomWindow` already checks a window lies inside the SubShift | `plannedStartTime/plannedEndTime` |
| Manager writes availability | Manager grant on `availability` is **read-only** (seed comment: status flipped by `AssignmentsService.create`) | plan text "Manager can still edit" conflicts (Q3) |
| Week boundaries | `AvailabilityController` assumes the week starts **Monday** | `weekStart` must be a Monday |
| Audit | `AssignmentsService` create/update/remove already write `AuditLog` | publish/close must too |

## Scope

Split into two PRs (Q7). **P2a** = items 1–6 (`weekly-schedule-lifecycle`); **P2b** = items 7–8
(`availability-deadline-and-planned-window`), built on P2a's `isClosed`.

1. **Schema** — P2a: `MasterShift.publishedAt DateTime?` (null = Nháp; `status` stays `ACTIVE` as
   today), `MasterShift.isClosed Boolean @default(false)`, `SubShift.isClosed Boolean @default(false)`.
   P2b: `Assignment.plannedStartTime / plannedEndTime DateTime?` (floating wall-clock convention;
   null = whole khung). No backfill: existing rows stay unpublished (Q8).
2. **Open a week** — `POST /schedules/weeks { branchId, weekStart, masterShiftTemplateId? }`:
   7 days Mon–Sun from the branch template (template id required only if the branch has more than
   one `ACTIVE` template), reuses the existing generation code, skips days that already exist
   (Q4), creates them unpublished. Returns the week payload.
3. **Read a week** — `GET /schedules/weeks/:weekStart?branchId=` (Manager/Admin): days → khung →
   assignments (with planned window) + availabilities (with custom window) + flags
   (`publishedAt`, `isClosed`, `registrationClosed`), sorted for the grid. No rule warnings (P3).
4. **Publish** — `POST /schedules/weeks/:weekStart/publish?branchId=` sets `publishedAt` on every
   unpublished day of that week (Q6); one `AuditLog` row.
5. **Close** — `PATCH /master-shifts/:id/closed { isClosed }`, `PATCH /sub-shifts/:id/closed { isClosed }`,
   audited, branch-scoped like other Manager writes; rejected with 409 while the day/khung still has
   assignments (Q5).
6. **Staff visibility** — Employee does not see assignments of unpublished days (theirs or
   others') in any read path; day/khung structure and closed flags stay visible so they can
   register (Q2).
7. **Availability rules** (Employee create/update/delete):
   - rejected after the deadline (Q3), message in Vietnamese;
   - rejected on a closed day/khung;
   - rejected if the SubShift's branch is not one of the employee's branches (spec-04,
     [`proposals/spec-04-availability-branch-membership-check.md`](../proposals/spec-04-availability-branch-membership-check.md)).
8. **Planned window** — `POST/PATCH /assignments` accept `plannedStartTime/plannedEndTime` (both or
   neither, inside the SubShift window, start < end). When created from an Availability with a
   custom window and no planned times in the body, copy the availability window.

## Out of scope

- TimeLog creation at publish and actual-hours editing (P4).
- Rule warnings / validation endpoint (P3); warnings never block publish.
- Notifications to staff; auto-suggest roster (M5).
- Weekday templates (D2: Tân Tạo T7/CN differences are edited on the draft by hand).
- Branch-scoping Employee reads of other branches' schedules (noted as follow-up, not P2).
- Frontend (P2/P3-FE).

## Acceptance (made-up names)

- **Open week.** Given NVL has one active template "Ngày" (Sáng 8–12, Trưa 12–16, Tối 16–21:30),
  when the NVL manager posts `weekStart = 2026-12-07`, then 7 MasterShifts 07–13/12 with 3 khung
  each exist, `publishedAt = null`, times `T08:00Z…T21:30Z` regardless of server TZ. Posting
  again creates nothing and returns the same week. `weekStart = 2026-12-08` (a Tuesday) → 400.
- **Other branch.** The NVL manager posts for Tân Tạo → 403.
- **Draft hidden.** Given An is assigned Sáng on Mon 07/12 (unpublished), when An lists
  `/assignments`, the row is not there; An still sees the Mon 07/12 khung and can register.
- **Publish.** When the manager publishes week 07/12, all 7 days get `publishedAt`, An now sees
  the assignment, and one audit row records who published.
- **Partial window.** Given Bình registered Sáng `10-12`, when the manager assigns Bình from that
  availability without times, then the assignment has planned `10:00–12:00`. Planned `07:00–12:00`
  → 400 (outside khung).
- **Deadline.** Given week 07/12 closes at end of Sat 05/12 (shop time), Chi creating availability
  at Sun 06/12 08:00 → 4xx with a Vietnamese message; at Sat 05/12 22:00 → 201.
- **Membership.** Dũng works only at Tân Tạo; registering on an NVL khung → 403.
- **Nghỉ / Đóng cửa.** Manager closes Tối of Thu 10/12 → `isClosed = true`; registering on it → 4xx;
  the week payload shows the khung closed. Closing Fri 11/12 marks the day closed (QĐ-27 style).
  Closing Tối of Wed 09/12 while An and Bình are assigned → 409; after removing both → 200.

## Decisions implemented

D1, D2 (partial windows, no weekday templates), QĐ-08, QĐ-15, QĐ-19, QĐ-26, QĐ-30 (state only),
QĐ-34, QĐ-37, TT-04 (by manual edit), TT-05.

## Decisions (Huy, 2026-11-29)

- **Q1** `publishedAt` timestamp; `MasterShift.status` untouched (stays `ACTIVE`, as generation sets today).
- **Q2** ~~Staff see draft day/khung + Nghỉ/Đóng cửa, never assignments of an unpublished day (own included).~~
  **Superseded 2026-12-05 by D8**: staff see their own draft assignments (greyed, "Nháp"); see backlog B22–B24.
- **Q3** Deadline = Sun 00:00 shop time before `weekStart` (`availabilityCloseHoursBefore = 24`
  from `weekStart` 00:00); opening = manager opens the week; only staff are blocked; Manager stays
  read-only on availability. Manager registering on behalf of staff → later (backlog B16).
- **Q4** Skip a date if the branch already has any MasterShift that date.
- **Q5** Closing a day/khung that still has assignments → 409 with a Vietnamese message
  ("Khung đã có người, gỡ phân ca trước khi đóng"); the manager removes them first. Reopening is always allowed.
- **Q6** Publish stamps only unpublished days; no unpublish; published days are edited directly,
  no extra confirmation in the API (every change is audited). The UI shows a warning that the day
  is already Đã chốt and changes are visible to staff immediately (P2/P3-FE).
- **Q7** Two PRs: P2a, P2b (see Scope).
- **Q8** No backfill.

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — How to store Nháp/Đã chốt?** (a) new `publishedAt` timestamp, leave `status` untouched
  (**recommended**: tells *when* and survives re-publish; `status` stays for templates/archiving);
  (b) reuse `ShiftStatus.DRAFT → ACTIVE`.
- **Q2 — What do staff see on a draft day?** (a) the day/khung (needed to register) + Nghỉ/Đóng cửa,
  but **no assignments, not even their own** (**recommended**, = QĐ-26 "nháp không hiện");
  (b) hide draft days entirely — breaks registration.
- **Q3 — Deadline rule.** "Hết thứ 7" = registration closes **Sun 00:00 shop time** before the week's
  Monday, i.e. `availabilityCloseHoursBefore = 24` counted back from `weekStart` 00:00 (not per
  khung) (**recommended**). Opening = when the manager opens the week; `availabilityOpenDaysBefore`
  stays unused. After the deadline only staff are blocked; the manager keeps **read-only** on
  availability (as today) and can still assign anyone. OK, or should the manager be able to
  add/edit registrations on behalf of staff?
- **Q4 — "Day already exists".** Skip a date if the branch already has *any* MasterShift that date
  (**recommended**), or only one from the same template?
- **Q5 — Closing (Nghỉ/Đóng cửa) a khung/day that already has assignments.** (a) reject (409) until the manager
  removes them (**recommended**, no silent data loss); (b) auto-delete them; (c) keep them and just
  flag. Reopening is always allowed.
- **Q6 — Publish semantics.** Publish only stamps days still unpublished; no "unpublish" in P2;
  edits after publish are allowed and audited (**recommended**). Publishing before the Saturday
  deadline is allowed (manager's call). Do you ever need to pull a published week back to Nháp?
- **Q7 — One PR or two?** P2 is the largest backend item. (a) one PR (**recommended**: one schema
  migration, items are coupled through the week payload); (b) split: P2a week+publish+closed+visibility,
  P2b availability rules + planned window.
- **Q8 — Existing data.** Backfill `publishedAt = createdAt` for MasterShifts already in the DB so
  staff don't lose today's schedule (**recommended**), or leave them unpublished (prod has only
  test data)?

## Depends on

P0 ✅, P1 ✅, spec-02 `expose-manager-availability-view` ✅ (all on `develop`).
Blocks P3, P4, P2/P3-FE. Frontend P0b (`feature/expose-manager-availability-view`) should merge
first so staff registration works end to end.

## API impact (for the P2/P3-FE brief)

- New: `POST /schedules/weeks`, `GET /schedules/weeks/:weekStart?branchId=`,
  `POST /schedules/weeks/:weekStart/publish?branchId=`, `PATCH /master-shifts/:id/closed`,
  `PATCH /sub-shifts/:id/closed`.
- Fields: `MasterShift.publishedAt`, `MasterShift.isClosed`, `SubShift.isClosed`,
  `Assignment.plannedStartTime/plannedEndTime` (in responses and create/update DTOs).
- Behaviour: Employee `/assignments` omits unpublished days; `/availability` create/update/delete can
  now fail for deadline, closed khung, wrong branch (Vietnamese messages for the UI to show).
