# P2-FE Manager weekly scheduling screen

Status: ready (all open questions answered by Huy 2026-12-04) — next: Pippo
Repo(s): frontend
Owner: Pippo · Builds on backend P2a `weekly-schedule-lifecycle` (merged, `develop` @ `a0b784c`)
Source: [`plans/2026-11-28-manager-parity-proposals.md`](../plans/2026-11-28-manager-parity-proposals.md) § P2/P3-FE,
[`briefs/P2-weekly-schedule-lifecycle.md`](P2-weekly-schedule-lifecycle.md), decision D5 in `CLAUDE.md`.

## Why

P2a gave the manager the weekly loop in the API (open week → staff register → build roster →
Chốt lịch, Đóng cửa / Nghỉ), but there is no screen for it. Since P2a merged, **every shift is a
draft, so staff see no assignments until a week is published** — and publishing is only possible
from Swagger today. This screen is what lets the manager stop using `Lịch kế hoạch` and
`Lưu đăng ký` in the sheet.

The plan's P2/P3-FE is split: this brief covers what the P2a API already supports. Rule warnings
come with P3 (backend validation endpoint), the planned partial window (`Tên 10-12`) with P2b.

## Code check (2026-12-04)

Backend `develop` @ `a0b784c`:
- `POST /schedules/weeks { branchId, weekStart, masterShiftTemplateId? }` → week payload; idempotent;
  400 (Vietnamese) when `weekStart` is not a Monday or the branch has 0 / several active templates.
- `GET /schedules/weeks/:weekStart?branchId=` → `{ branchId, weekStart, weekEnd, registrationDeadline,
  registrationClosed, days: [{ id, workDate, title, startTime, endTime, note, publishedAt, isClosed,
  subShifts: [{ id, title, type, startTime, endTime, requiredHeadcount, maxAssignments, isClosed, note,
  assignments: [{ id, employeeId, employeeName, availabilityId, status, note }],
  availabilities: [{ id, employeeId, employeeName, startTime, endTime, status, note }] }] }] }`.
  Days not opened are absent. Lists sorted by name. Permission: `generate` on `master-shifts`
  (Admin, Manager of that branch) — **not** Staff.
- `POST /schedules/weeks/:weekStart/publish?branchId=` (permission `publish` on `master-shifts`),
  404 "Tuần này chưa được mở" if nothing opened.
- `PATCH /master-shifts/:id/closed` and `PATCH /sub-shifts/:id/closed { isClosed }`; closing with
  assignments → 409 "Khung đã có người, …"; `POST/PATCH /assignments` into a closed day/khung → 409.
- Assignments are still created with the existing `POST /assignments { employeeId, subShiftId, availabilityId? }`
  and removed with `DELETE /assignments/:id`.
- `MasterShift` / `SubShift` responses now carry `publishedAt` / `isClosed`.

Frontend `develop` @ `90e7bed`:
- `/rosters` = `WeeklyScheduleView` per branch tab (older roster view built on per-day calls);
  `/schedules` just redirects to `/rosters`.
- `/availabilities` = spec-03 card list (interim manager availability screen).
- `/my-availabilities/[id]` (staff registration) reads `/master-shifts` by branch; `/my-calendars`
  reads the staff's assignments (now published days only — backend does the filtering).
- No caller of `/schedules/weeks`, no publish or close action anywhere. B15 nav fix is merged.

## Scope

1. **Week screen** for Admin/Manager at `/rosters` (Q1): branch tabs (managed branches only) +
   week navigator (Mon–Sun). Status chip per week: **Chưa mở** (no days) / **Nháp** / **Đã chốt**
   (all days published) / **Chốt một phần** (some days). Shows the registration deadline and whether
   registration is closed.
2. **Mở đăng ký tuần** — when the week has no days (or some missing): button calls
   `POST /schedules/weeks`; if the API answers "nhiều mẫu ca", let the manager pick the template
   and retry.
3. **Tab Đăng ký** (read-only): employee rows × (day × khung) columns, cell `x` (whole khung),
   `10-12` (custom window), empty (not registered); closed khung shown as "Nghỉ", closed day as
   "Đóng cửa". Rows per Q5.
4. **Tab Lịch**: day rows × khung columns (like `Lịch kế hoạch`). Cell = chips with employee names
   + `x/định mức` counter (e.g. `1/2`, highlighted when under `requiredHeadcount`, simple count
   only — real rule warnings are P3). Click a cell → picker per Q2 → `POST /assignments`
   (passes `availabilityId` when the person registered); chip ✕ → `DELETE /assignments/:id`.
   Show API errors (409 etc.) as the Vietnamese message from the API.
5. **Đóng cửa / Nghỉ** toggles on day and khung → `PATCH …/closed`; on 409 show the message.
   Closed cells greyed with "Đóng cửa" / "Nghỉ", not clickable for assigning.
6. **Chốt lịch** button → confirm dialog (Q3) → publish → refresh, chip becomes Đã chốt.
   On a published day, any change shows a warning banner "Lịch đã chốt — thay đổi sẽ hiện ngay
   cho nhân viên" (D5, no extra blocking).
7. **Per-employee weekly hours footer** on Tab Lịch: sum of assigned khung hours per employee
   (whole khung for now), to balance hours by eye (QĐ-20 soft rule 4).
8. **Staff registration** (`/my-availabilities/…`): closed khung/day shown as "Nghỉ" / "Đóng cửa"
   and not selectable (from `isClosed` on the master/sub shift responses).
9. **Nav**: one menu entry for the week screen; retire the spec-03 card list and old roster view
   per Q1. Vietnamese copy, desktop-first, must work on a phone (Q4).

## Out of scope

- Rule warnings panel / inline markers (P3 + P3-FE).
- Planned partial window on an assignment and pre-filling it from `10-12` (P2b + follow-up FE).
- Showing the deadline / "đã hết hạn đăng ký" to staff (needs P2b; staff can't call
  `/schedules/weeks`).
- Actual hours, payroll (P4, P5). Manager registering for staff (B16).

## Acceptance (made-up names; NVL = Sáng 8–12, Trưa 12–16, Tối 16–21:30, định mức 2)

- **Open.** Given week 07/12 is not opened, the NVL manager sees "Chưa mở" and **Mở đăng ký tuần**;
  clicking it shows 7 days × 3 khung, chip **Nháp**, deadline "hết Thứ 7 05/12".
- **Registrations.** Given An registered Sáng Mon (x) and Bình registered Sáng Mon `10-12`, Tab Đăng ký
  shows `x` in An's row and `10-12` in Bình's row under Mon Sáng.
- **Assign.** Clicking Mon Sáng lists An and Bình first (with `x` / `10-12`), then other NVL staff
  marked "Chưa đăng ký"; picking An adds the chip and the counter shows `1/2`.
- **Nghỉ.** Toggling Nghỉ on Thu Tối while Chi is assigned shows "Khung đã có người, …" and nothing
  changes; after removing Chi it greys out as "Nghỉ"; Chi's registration screen shows Thu Tối as "Nghỉ".
- **Publish.** **Chốt lịch** → confirm → chip **Đã chốt**; An now sees Mon Sáng in `/my-calendars`.
  Removing An afterwards shows the "Lịch đã chốt" banner and takes effect.
- **Scope.** A manager of NVL sees only the NVL tab; a staff account has no menu entry and gets 403
  on the route.
- **Phone.** At 390 px wide the manager can open, assign, close and publish; the grid scrolls
  horizontally inside its own container with the day column sticky, the page itself does not (Q4).

## Decisions implemented

D1, D2, D5 (P2 Q1–Q8), QĐ-08, QĐ-15, QĐ-16 (display only), QĐ-19 (display), QĐ-20 (hours balance by eye),
QĐ-26, QĐ-30, QĐ-34, QĐ-37, TT-04 (manager edits the draft), TT-05.

## Decisions (Huy, 2026-12-04)

- **Q1** Rebuild `/rosters` as the week screen (tabs Đăng ký + Lịch); `/availabilities` redirects to
  its Đăng ký tab; remove the spec-03 card list and the old `WeeklyScheduleView`; `/schedules` keeps
  redirecting to `/rosters`. One menu entry.

- **Q2** Picker: registered people first with their `x` / `10-12`, then the branch's other staff
  labelled "Chưa đăng ký"; people past their termination date hidden.
- **Q3** Confirm dialog before Chốt lịch: "Chốt lịch tuần 07/12 – 13/12? Nhân viên sẽ thấy lịch ngay."
- **Q4** Phone: the same grid, scrolling horizontally (day column sticky), not a one-day view.
- **Q5** Tab Đăng ký rows: all active staff of the branch A→Z, including people with no registration.

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — Where does the screen live?** (a) rebuild **`/rosters`** as the week screen (both tabs) and
  turn `/availabilities` into a redirect to its Đăng ký tab; remove the spec-03 card list and old
  `WeeklyScheduleView` (**recommended**: one place for the manager, `/schedules` already points there);
  (b) new route, keep the old screens for a while.
- **Q2 — Who appears in the picker?** Registered people first (with their `x` / `10-12`), then all
  other staff of that branch marked "Chưa đăng ký"; people past their termination date hidden
  (**recommended**, warnings never block per the plan). Or registered people only?
- **Q3 — Confirm before Chốt lịch?** Yes, a dialog "Chốt lịch tuần 07/12 – 13/12? Nhân viên sẽ thấy lịch
  ngay." (**recommended**); no undo exists (Q6 of P2).
- **Q4 — Phone layout.** On a phone show **one day at a time** (day picker + 3–4 khung stacked);
  the full grid only on wide screens (**recommended**). Or a horizontally scrolling grid?
- **Q5 — Rows in Tab Đăng ký.** All active staff of the branch A→Z, including people who registered
  nothing (= sheet form with names prefilled, shows who hasn't registered) (**recommended**), or only
  people with at least one registration?

## Depends on

Backend P2a ✅ (re-seed done on the DB used for testing — new `publish` permission and Employee
`read:assignments` condition). Not blocked by P2b or P3.

## API impact

None new. Uses the P2a endpoints above plus existing `/assignments`, `/employees`, `/branches`.
If Pippo finds the employee list per branch missing or unscoped for the picker, he notes it for Ben
in the PR text instead of working around it.
