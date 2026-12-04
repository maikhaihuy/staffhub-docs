# P3 Schedule rule validation (warnings)

Status: ready (Q1–Q5 answered by Huy 2026-12-05) — next: Ben
Repo(s): backend (frontend P3-FE warnings panel follows, written after this PR's "API changes")
Owner: Ben · Source: [`plans/2026-11-28-manager-parity-proposals.md`](../plans/2026-11-28-manager-parity-proposals.md) § P3

## Why

In the sheet the manager (or Claude, QĐ-11) checks every week against the `Quy tắc` tab by eye:
nobody unregistered, probation staff never alone, nobody on all 3 khung, nobody past their last day,
every khung at định mức, Sunday 10–16 at 3 people. StaffHub now has the whole week (P2a/P2b) but
shows only a raw `1/2` counter. P3 gives the manager a list of rule warnings for the week so the
draft can be fixed before **Chốt lịch**. Warnings never block (plan M2, P2 Q6). The same pure
function is the base for auto-suggest later (M5).

## Code check (2026-12-05, `staffhub-backend` `origin/develop` @ `e733556`)

- No rule validation exists (only DTO validation and the task-gate warnings of check-out).
- Data available for every rule:
  - `SubShift.requiredHeadcount` (định mức, minimum) and `maxAssignments` (ceiling) — P1.
  - `CoverageRequirement { branchId, daysOfWeek[], startTime, endTime, minHeadcount }` — P1; seed has
    NVL Sunday 10:00–16:00 ≥ 3 (QĐ-38).
  - `BranchScheduleConfig.maxKhungPerDay` — P1; seed = 2 (QĐ-20 "không cả 3 khung", TT-07 "không quá 2 ca").
  - `Employee.probationStartDate / officialStartDate` (DateTime), `terminationDate` (Date) — P1.
  - `Availability.startTime/endTime` (null = whole khung), `Assignment.plannedStartTime/plannedEndTime`
    (null = whole khung) — P2b; `isClosed` on day/khung — P2a.
- `src/common/helpers/schedule.helper.ts` has the week helpers (`parseWeekStart`, `weekDates`,
  `isEffectivelyClosed`, …) to reuse. The week read in `src/modules/schedules/` already loads days →
  khung → assignments + availabilities in one query; the validator needs the same plus employee
  dates and the branch's config/coverage rows.
- Backlog B10 ("`maxAssignments` not enforced server-side") is answered by `OVER_CAPACITY` here.

## Scope

1. `GET /schedules/weeks/:weekStart/validation?branchId=` → `ScheduleWarning[]`, same permission and
   branch scope as `GET /schedules/weeks/:weekStart` (Admin, Manager of the branch). Week not opened
   → `[]` (not 404), so the UI can call it unconditionally.
   ```
   { level: 'hard', code, date (YYYY-MM-DD), subShiftId?, employeeId?,
     from?, to? (floating times, for coverage gaps), message (Vietnamese) }
   ```
   Sorted by date, then khung start. `level` is always `hard` for now (Q5: no soft rules); the field
   stays so soft rules can be added later without an API change.
2. A **pure function** `validateWeek(input) → ScheduleWarning[]` (no Prisma inside), input built by the
   service from one load. Unit tests from real sheet weeks (made-up names).
3. "Present" = an assignment's planned window, or the whole khung when it has none. Closed days and
   closed khung produce no warnings and count nobody. All days of the week are checked, published or not.
4. **Hard** rules (red):
   - `NOT_REGISTERED` — assigned without a registration for that khung (TT-07 (3), QĐ-15).
   - `OUTSIDE_REGISTERED_WINDOW` — registered `10-12` but planned (or whole khung) goes outside it.
   - `TERMINATED` — work date ≥ `terminationDate` (QĐ-24, TT-07 (4)).
   - `MAX_KHUNG_PER_DAY` — more assignments that day than `maxKhungPerDay` (Q2).
   - `PROBATION_WITHOUT_OFFICIAL` — during some part of a probation employee's window nobody
     non-probation is present at the branch (QĐ-20 (1), TT-07 (2)); `from/to` = the uncovered part (Q1).
   - `UNDER_HEADCOUNT` — at some moment of the khung fewer people present than `requiredHeadcount`
     (QĐ-08, QĐ-18, TT-01); `from/to` = the gap (Q3).
   - `UNDER_COVERAGE` — at some moment of a `CoverageRequirement` window fewer than `minHeadcount`
     present at the branch (QĐ-38); `from/to` = the gap.
   - `OVER_CAPACITY` — more assignments in the khung than `maxAssignments` (when set).
5. No soft / info rules (Q5). Fairness of hours stays in the P2-FE hours footer.
6. Messages in Vietnamese with names and times, e.g. "Chưa đăng ký: An – Sáng T2 07/12",
   "Thiếu người: Sáng T2 07/12 08:00–10:00 có 1/2", "Thử việc không có nhân viên chính thức đi kèm: Bình 16:00–18:00 T3 08/12".

## Out of scope

Blocking publish or assign on warnings (Q4: red warnings never block; publishing with a short khung
is the manager's accepted choice); auto-suggest (M5); warnings across branches (an
employee working both branches the same day, Q2); the frontend panel (P3-FE); payroll rules.

## Acceptance (made-up names; NVL Sáng 8–12, Trưa 12–16, Tối 16–21:30, định mức 2; CN 10–16 ≥ 3; max 2 khung/day)

- Mon: Sáng An + Chi (both registered `x`), no other issue → no warning for Mon Sáng.
- Mon Trưa only Chi → `UNDER_HEADCOUNT` 12:00–16:00 "có 1/2".
- Tue: Dung (probation) on Tối with nobody else 16:00–18:00, An from 18:00 → `PROBATION_WITHOUT_OFFICIAL`
  16:00–18:00 for Dung (and `UNDER_HEADCOUNT` 16:00–18:00).
- Wed: An on Sáng, Trưa and Tối → one `MAX_KHUNG_PER_DAY` for An.
- Thu: Bình registered Sáng `10-12`, assigned whole Sáng → `OUTSIDE_REGISTERED_WINDOW`; with planned
  10–12 → none (but Sáng may get `UNDER_HEADCOUNT` 08:00–10:00).
- Fri: Em assigned, not registered → `NOT_REGISTERED`; Em's `terminationDate` = Fri → also `TERMINATED`.
- Sun: Sáng An + Chi + Bình `10-12`, Trưa An + Chi + Em → no `UNDER_COVERAGE`; drop Bình → `UNDER_COVERAGE`
  10:00–12:00 "có 2/3".
- Thu Tối closed (Nghỉ) → no warnings for it; Sat closed (Đóng cửa) → none for Sat.
- Unit tests replay at least one real NVL week and one Tân Tạo week from the sheets (names replaced),
  agreeing with what the manager accepted there.

## Decisions implemented

D2, D5, QĐ-08, QĐ-15, QĐ-18, QĐ-20, QĐ-24, QĐ-38, TT-01, TT-04 (via the edited draft), TT-07.

## Decisions (Huy, 2026-12-05)

- **Q1** "Người cũ" = anyone not in probation on that date (`officialStartDate ≤ date`, or no probation
  dates) and not terminated; probation = `probationStartDate ≤ date < officialStartDate` (or no official
  date yet). Huy would *prefer* longer-tenured staff alongside a probation employee, but that preference
  is skipped for now (no soft rules, Q5). UI/messages say "nhân viên chính thức", not "người cũ"
  (avoids reading it as "đã nghỉ việc").

- **Q2** `MAX_KHUNG_PER_DAY` counts only the khung of the branch being validated.
- **Q3** Headcount and coverage are checked minute by minute (partial windows count only for their window).
- **Q4** Red warnings never block Chốt lịch; the manager may publish a short-staffed week on purpose.
  (P3-FE: the publish dialog can show "Còn N cảnh báo đỏ".)
- **Q5** (c) No soft rules for now (no `SPLIT_DAY`, no hours-fairness warning).

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — Who counts as "người cũ" for a probation employee?** (Source: QĐ-20 luật cứng (1) "người thử việc phải đi cùng ít nhất 1 người cũ"; TT-07 (2) "suốt giờ làm của người thử việc luôn có ít nhất 1 người cũ cùng có mặt". Huy asked 2026-12-05 whether it means a terminated employee — clarification pending.) Anyone not in probation on that date:
  `officialStartDate ≤ date`, or no probation dates at all (**recommended**); the probation period is
  `probationStartDate ≤ date < officialStartDate` (or no official date yet). OK?
- **Q2 — Max khung per day across branches?** Count only the khung **in this branch** (**recommended**:
  each branch is planned separately, QĐ-32; nobody works both branches the same day today). Or count both
  branches?
- **Q3 — Headcount with partial windows.** Check minute by minute (Sáng with An + Chi `10-12` is short
  08:00–10:00) (**recommended**: matches QĐ-38 and the `10-12` habit). Or just count people in the khung
  (would say 2/2)?
- **Q4 — Do red warnings block Chốt lịch?** No: the publish dialog says "Còn N cảnh báo đỏ" and the
  manager decides (**recommended**, warnings never block). Or block publish until red warnings are 0?
- **Q5 — Soft / info rules.** (a) Only `SPLIT_DAY` (soft): someone works two khung with a gap in
  between (e.g. Sáng + Tối) — the "chia nhỏ lắt nhắt" that QĐ-09/QĐ-20 (3) want to avoid; fairness of
  hours stays in the P2-FE hours footer, no warning (**recommended**). (b) Also an info warning when
  an employee's weekly hours are far above/below the average (needs a threshold). (c) No soft rules
  for now.

## Depends on

P1 ✅, P2a ✅, P2b ✅ (all on `develop`). Not blocked by P2b-FE or B20.

## API impact (for the P3-FE brief)

New `GET /schedules/weeks/:weekStart/validation?branchId=` returning `ScheduleWarning[]` as above.
No change to existing endpoints.
