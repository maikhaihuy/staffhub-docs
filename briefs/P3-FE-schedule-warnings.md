# P3-FE Rule warnings on the manager's week screen

Status: ready (Q1–Q3 answered by Huy 2026-12-05, "làm đơn giản trước") — PR #72 merged, Pippo can start
Repo(s): frontend
Owner: Pippo · Builds on backend P3 `schedule-rule-validation` (PR #72, merged `dcefbc2` + `e065e70`,
archived `0a1f6fc`) and P2-FE `/rosters` week screen (merged).
Source: [`briefs/P3-schedule-rule-validation.md`](P3-schedule-rule-validation.md), decision D7 in `CLAUDE.md`.

## Why

The manager builds the week on `/rosters` but only sees a raw `x/định mức` counter. Since QĐ-39 that
counter is even misleading: Sáng has định mức 1, yet 10–12 needs 2 people, and Tối 18–21:30 needs 2.
P3 gives a list of rule warnings for the week; this item shows them where the manager works, so the
draft is fixed before **Chốt lịch** (warnings never block, D7).

## API (from PR #72 "API changes", merged into backend `develop`)

- `GET /schedules/weeks/:weekStart/validation?branchId=` → `ScheduleWarning[]`. Same permission and branch
  scope as `GET /schedules/weeks/:weekStart`. A week not opened → `[]` (call it unconditionally).
- `ScheduleWarning = { level: 'hard', code, date: 'YYYY-MM-DD', subShiftId?, employeeId?, from?, to?, message }`.
  `level` is always `hard` for now. `from/to` are floating times (ISO, `to` exclusive) for the
  uncovered range. `message` is ready-made Vietnamese, e.g. "Thiếu người: Sáng T2 07/12 08:00–10:00 có 1/2".
  Sorted by date, then khung start.
- Which ids each code carries:

| Code | Meaning | `subShiftId` | `employeeId` | `from/to` |
|---|---|---|---|---|
| `NOT_REGISTERED` | assigned without a registration | ✓ | ✓ | – |
| `OUTSIDE_REGISTERED_WINDOW` | planned time outside the registered `10-12` | ✓ | ✓ | – |
| `TERMINATED` | work date ≥ termination date | ✓ | ✓ | – |
| `MAX_KHUNG_PER_DAY` | more khung that day than allowed | – | ✓ | – |
| `PROBATION_WITHOUT_OFFICIAL` | probation employee without a non-probation colleague; message ends "(quản lý đứng kèm?)" | ✓ | ✓ | ✓ |
| `UNDER_HEADCOUNT` | khung below định mức at some moment | ✓ | – | ✓ |
| `OVER_CAPACITY` | more people than `maxAssignments` | ✓ | – | – |
| `UNDER_COVERAGE` | branch-wide window below its minimum (e.g. 10–12 ≥ 2, CN 12–16 ≥ 3) | – | – | ✓ |

- Closed days/khung produce no warnings. No change to existing endpoints.
- Known limit (backlog B25): leave and `ABSENT` assignments are not considered yet.

## Scope

1. **Fetch** the validation with the week (same branch + week) and **refetch after every change** on
   the week: assign, remove, edit planned window, Đóng cửa / Nghỉ, open week. Days/khung published or not
   are all checked.
2. **Warnings panel** on Tab Lịch: count in the header ("3 cảnh báo"), list grouped by day showing
   `message` as-is; clicking an item scrolls to / highlights the day and khung (or the employee's chip).
   Empty state "Không có cảnh báo". Desktop: a column on the right of Tab Lịch; phone: a collapsible
   block above the grid (Q1).
3. **Inline markers** on Tab Lịch:
   - khung cell red-bordered when a warning has its `subShiftId` (`UNDER_HEADCOUNT`, `OVER_CAPACITY`,
     and the per-person codes);
   - the employee's chip red when a warning has both `subShiftId` and `employeeId`;
   - `MAX_KHUNG_PER_DAY` marks all of that employee's chips that day;
   - `UNDER_COVERAGE` (no khung) marks the **day row** with the time range (e.g. "12:00–16:00 thiếu 1").
   Tooltip / tap shows the message(s).
4. **Counter** `x/định mức` stays, but its colour comes only from the warnings: red when the khung has an
   `UNDER_HEADCOUNT` warning, neutral otherwise (Q2).
5. **Publish dialog**: adds "Còn N cảnh báo đỏ." when N > 0 (P3 Q4); still allows Chốt lịch.
6. **No hint in the assign picker** (Q3); the warnings refresh right after each pick.
7. Vietnamese copy, works at 390 px (panel collapsible above the grid on a phone).

## Out of scope

Soft rules / fairness warnings (D7: none); blocking publish; auto-suggest (M5); warnings on Tab Đăng ký;
showing warnings to staff.

## Acceptance (made-up names; NVL with the QĐ-39 config from the P3 brief)

- Week 07/12 opened, Mon Sáng only An → panel "Thiếu người giờ cao điểm: T2 07/12 10:00–12:00 có 1/2"
  (exact text from the API), Mon row marked "10:00–12:00"; header shows the count.
- Assign Chi `10-12` to Mon Sáng → the warning disappears without reloading the page.
- Assign Em (not registered) to Tue Trưa → Tue Trưa cell red, Em's chip red, panel "Chưa đăng ký: …".
- Assign An to Wed Sáng, Trưa, Tối → all three of An's Wed chips marked, one panel item.
- Dung (probation) alone on Tue Tối 16–18 → panel message ends "(quản lý đứng kèm?)".
- Close Tue Tối (after removing people) → its warnings disappear.
- Chốt lịch with 2 warnings left → dialog shows "Còn 2 cảnh báo đỏ." and publishing still works.
- A week with no problems → "Không có cảnh báo", no markers.
- 390 px: panel collapses above the grid; tapping an item scrolls the grid to the cell.

## Decisions implemented

D7 (P3 Q1–Q6, QĐ-39 config), QĐ-08, QĐ-15, QĐ-20, QĐ-24, QĐ-39, TT-07, TT-13.

## Decisions (Huy, 2026-12-05) — keep it simple first

- **Q1** Panel = right column on desktop, collapsible block above the grid on a phone.
- **Q2** Keep the `x/định mức` counter, coloured from the warnings only.
- **Q3** No picker hints for now.

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — Where is the panel?** A column on the right of Tab Lịch on desktop, collapsible block above
  the grid on a phone (**recommended**: always visible while assigning). Or a drawer opened by a
  "Cảnh báo (3)" button?
- **Q2 — The `x/định mức` counter.** Keep it, but colour it only from the warnings (red when the khung
  has an `UNDER_HEADCOUNT`), so it never says "ok" while 10–12 is short (**recommended**). Or remove it and
  rely on the warnings only?
- **Q3 — Hint in the assign picker.** None for now: the warnings update right after each pick
  (**recommended**, keeps the picker simple). Or show per person "sẽ vượt 2 khung/ngày" / "thử việc"
  before picking (needs the FE to re-implement part of the rules)?

## Depends on

Backend P3 PR #72 ✅ merged (re-seed the DEV DB for the QĐ-39 config). P2-FE ✅, P2b-FE ✅ merged.

## API impact

None new.
