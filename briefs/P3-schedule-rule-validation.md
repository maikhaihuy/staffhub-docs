# P3 Schedule rule validation (warnings)

Status: in progress (backend, `feature/schedule-rule-validation`, PR #72) — QĐ-39 table and Q6 = (a) confirmed by Huy 2026-12-05
Repo(s): backend (frontend P3-FE warnings panel follows, written after this PR's "API changes")
Owner: Ben · Source: [`plans/2026-11-28-manager-parity-proposals.md`](../plans/2026-11-28-manager-parity-proposals.md) § P3

## Why

In the sheet the manager (or Claude, QĐ-11) checks every week against the `Quy tắc` tab by eye:
nobody unregistered, probation staff never alone, nobody on all 3 khung, nobody past their last day,
every khung at định mức, the staggered start times of QĐ-39 (Sáng 8h + 10h, Tối 16h + 18h, Sunday
2 + 1). StaffHub now has the whole week (P2a/P2b) but
shows only a raw `1/2` counter. P3 gives the manager a list of rule warnings for the week so the
draft can be fixed before **Chốt lịch**. Warnings never block (plan M2, P2 Q6). The same pure
function is the base for auto-suggest later (M5).

## Code check (2026-12-05, `staffhub-backend` `origin/develop` @ `e733556`)

- No rule validation exists (only DTO validation and the task-gate warnings of check-out).
- Data available for every rule:
  - `SubShift.requiredHeadcount` (định mức, minimum) and `maxAssignments` (ceiling) — P1.
  - `CoverageRequirement { branchId, daysOfWeek[], startTime, endTime, minHeadcount }` — P1; seed has
    NVL Sunday 10:00–16:00 ≥ 3 (old QĐ-38, now outdated — see "Headcount rules" below).
  - `BranchScheduleConfig.maxKhungPerDay` — P1; seed = 2 (QĐ-20 "không cả 3 khung", TT-07 "không quá 2 ca").
  - `Employee.probationStartDate / officialStartDate` (DateTime), `terminationDate` (Date) — P1.
  - `Availability.startTime/endTime` (null = whole khung), `Assignment.plannedStartTime/plannedEndTime`
    (null = whole khung) — P2b; `isClosed` on day/khung — P2a.
- `src/common/helpers/schedule.helper.ts` has the week helpers (`parseWeekStart`, `weekDates`,
  `isEffectivelyClosed`, …) to reuse. The week read in `src/modules/schedules/` already loads days →
  khung → assignments + availabilities in one query; the validator needs the same plus employee
  dates and the branch's config/coverage rows.
- Backlog B10 ("`maxAssignments` not enforced server-side") is answered by `OVER_CAPACITY` here.

## Headcount rules (QĐ-39, 2026-11-29 — replaces QĐ-18 "2–2–2" and makes QĐ-38 soft for NVL)

QĐ-39 (NVL `Quy tắc` tab): T2–T7 Sáng 1 person from 8h + 1 from 10h; Trưa 2; Tối every day 1 from 16h +
1 from 18h; Sunday 2 people 8–16 + a 3rd from 10h to 16h, or from 12h when short. Hard minimums, minute
by minute, and how they map to existing P1 data (**no new model needed**):

| Window | Min | P1 data |
|---|---|---|
| Sáng 08:00–12:00, every day | 1 | khung Sáng `requiredHeadcount = 1` |
| 10:00–12:00, every day | 2 | `CoverageRequirement` days 0–6, 10:00–12:00, 2 |
| Sunday 08:00–10:00 | 2 | `CoverageRequirement` day 0, 08:00–10:00, 2 |
| Trưa 12:00–16:00, every day | 2 | khung Trưa `requiredHeadcount = 2` |
| Sunday 12:00–16:00 | 3 | `CoverageRequirement` day 0, 12:00–16:00, 3 |
| Tối 16:00–21:30, every day | 1 | khung Tối `requiredHeadcount = 1` |
| 18:00–21:30, every day | 2 | `CoverageRequirement` days 0–6, 18:00–21:30, 2 |

Soft parts of QĐ-38/QĐ-39 are **not checked** (Q5 = no soft rules): a 3rd person on Sunday 10–12, a
named employee preferred for the 8h start, rotating evenings and alternating 16h/18h.
Ben updates the NVL demo config in `prisma/seed.ts` to this table (it still seeds 2–2–2 and Sunday
10–16 ≥ 3). The real config is entered by the manager on the branch settings screen (P1-FE) or imported (P6).
Tân Tạo keeps TT-01/TT-04 (1–1–1–2, weekend differences edited on the draft).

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
     (QĐ-08, QĐ-39, TT-01); `from/to` = the gap (Q3).
   - `UNDER_COVERAGE` — at some moment of a `CoverageRequirement` window fewer than `minHeadcount`
     present at the branch (QĐ-39); `from/to` = the gap; one warning per requirement row.
   - `OVER_CAPACITY` — more assignments in the khung than `maxAssignments` (when set).
5. No soft / info rules (Q5). Fairness of hours stays in the P2-FE hours footer.
6. Messages in Vietnamese with names and times, e.g. "Chưa đăng ký: An – Sáng T2 07/12",
   "Thiếu người: Sáng T2 07/12 08:00–10:00 có 1/2", "Thử việc không có nhân viên chính thức đi kèm: Bình 16:00–18:00 T3 08/12".

## Out of scope

Blocking publish or assign on warnings (Q4: red warnings never block; publishing with a short khung
is the manager's accepted choice); auto-suggest (M5); warnings across branches (an
employee working both branches the same day, Q2); the frontend panel (P3-FE); payroll rules.

## Acceptance (made-up names; NVL Sáng 8–12, Trưa 12–16, Tối 16–21:30; config = the QĐ-39 table above; max 2 khung/day)

- Mon Sáng: An whole + Chi `10-12` (both registered so) → no warning (08–10 has 1, 10–12 has 2).
- Mon Sáng only An → `UNDER_COVERAGE` 10:00–12:00 "có 1/2".
- Mon Trưa only Chi → `UNDER_HEADCOUNT` 12:00–16:00 "có 1/2".
- Tue Tối: An whole + Giang `18-21:30` → no warning. Only An → `UNDER_COVERAGE` 18:00–21:30 "có 1/2".
- Tue Tối: Dung (probation) whole + An `18-21:30` → `PROBATION_WITHOUT_OFFICIAL` 16:00–18:00 for Dung,
  no headcount warning (16–18 needs 1); message ends "(quản lý đứng kèm?)" (Q6).
- Wed: An on Sáng, Trưa and Tối → one `MAX_KHUNG_PER_DAY` for An.
- Thu: Bình registered Sáng `10-12`, assigned whole Sáng → `OUTSIDE_REGISTERED_WINDOW`; planned 10–12 → none.
- Fri: Em assigned, not registered → `NOT_REGISTERED`; Em's `terminationDate` = Fri → also `TERMINATED`.
- Sun: Sáng An + Chi, Trưa An + Chi + Em, Tối Bình + Giang `18-21:30` → no warning (a 3rd person on 10–12
  is only a preference). Drop Em → `UNDER_COVERAGE` 12:00–16:00 "có 2/3". Sun Sáng only An →
  `UNDER_COVERAGE` 08:00–10:00 "có 1/2" and 10:00–12:00 "có 1/2".
- Thu Tối closed (Nghỉ) → no warnings for it; Sat closed (Đóng cửa) → none for Sat.
- Unit tests replay at least one real NVL week **from 30/11/2026 on** (QĐ-39 rules) and one Tân Tạo week
  (names replaced), agreeing with what the manager accepted there.

## Decisions implemented

D2, D7, QĐ-08, QĐ-15, QĐ-20, QĐ-24, QĐ-39 (replaces QĐ-18; QĐ-38 now soft), TT-01, TT-04 (via the edited draft), TT-07, TT-13 (Q6).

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
- **QĐ-39 table** (Headcount rules above) confirmed as the NVL configuration; no branch-specific code.
- **Q6** (a) One red `PROBATION_WITHOUT_OFFICIAL` for both branches; the message ends "(quản lý đứng kèm?)" (TT-13).

## Open question added 2026-12-05 (QĐ-39 / TT-13 update)

- **Q6 — Probation employee alone at Tân Tạo.** TT-13 (16/11): when no experienced colleague is on the
  plan, the manager stands with the probation employee herself (not on the plan), and Claude only
  "nhắc nhẹ" — not a scheduling error. NVL (QĐ-20) still treats it as a hard rule. (a) Keep one red
  `PROBATION_WITHOUT_OFFICIAL` for both branches, message adds "(quản lý đứng kèm?)"; it never blocks
  anyway (**recommended**: one rule, no per-branch switch). (b) Per-branch: red at NVL, an info note at
  Tân Tạo (needs a branch setting, and re-opens soft levels that Q5 dropped).
  → **Answered (a)**, see Decisions.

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
