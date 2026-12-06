# StaffHub Manager role — Google Sheets parity plan (2026-11-28)

> **2026-12-06:** kept as the original plan. Current phases: [`../roadmap.md`](../roadmap.md); requirements by
> module: [`../requirements/`](../requirements/); ticket states: [`../board.md`](../board.md). Several details below
> were superseded by decisions D2–D10 (e.g. QĐ-39 headcount, staff see draft shifts).

Goal (confirmed by user 2026-11-28): **StaffHub fully replaces the Google Sheets system** for the
Manager role, with **one month of parallel running** before cutover.

Source of truth for requirements: the live sheets
- `NVL – Xếp ca & Lương (hệ thống mới)` (manager, id `1rlkRkiJ6YT1vHmYBKz6Ie7hO78X9dIr7LCyXY63wBYY`)
- `NVL – Đăng ký ca (nhân viên)` (employee, id `1TZXUqZbcO73FHj10QKeyE45mnYZ8oUeNpxsRs88CLvA`)
- `Tân Tạo – Xếp ca & Lương (quản lý)` / `Tân Tạo – Đăng ký ca (nhân viên)` (same structure)
- The `Quyết định` tab (QĐ-01…QĐ-38, TT-01…TT-11) is the field-tested requirement log. Every
  OpenSpec proposal below cites the QĐ it implements.

Code audited: `staffhub-backend` / `staffhub-frontend`, both `develop` after the user's pull on
2026-11-28 (backend `bf2beaf`, frontend `28f630e`).

## Confirmed decisions (2026-11-28)

| # | Decision |
|---|---|
| D1 | Replace the sheets entirely; 1-month parallel run. |
| D2 | No duty/role split (no Pha chế / Thu ngân). Keep the sheet's model: branch template → fixed khung per day → assign employees from availability. Partial windows (e.g. `10-12`) must be supported both for availability and for assignment. |
| D3 | No employee check-in/check-out for now. The Manager corrects actual hours when reality differs from the plan (OT, leaving early, absent, unscheduled worker) — same as the `Giờ làm` tab. |
| D4 | Shift-revenue bonus (tam suất), OT approval flow and OT multiplier ≠ 1 are **deferred** (not coded now, will be added later). |

## Code state found on `develop`

Already there and reusable:
- `MasterShiftTemplate` → `SubShiftTemplate` (with `maxAssignments`) → `POST /master-shifts/generate` (one template + one date per call).
- `Availability` per `SubShift` with optional custom `startTime/endTime` (`BranchScheduleConfig.allowCustomAvailabilityTime`).
- `Assignment` with `availabilityId`, `actualStartTime/actualEndTime`, `status` (`SCHEDULED | IN_PROGRESS | COMPLETED | ABSENT`); `AttendanceAction.MANAGER_ADJUST` exists.
- `Employee.probationStartDate / officialStartDate`; `EmployeeHourlyRate` with `effectiveDate / endDate` (= tab `Nhân viên` rate history).
- `TimeLog` → `PayPeriod` → `PayrollEntry` (payroll from VERIFIED time logs: hours × rate valid on the work date × `multiplier`), plus `PayrollEntry.bonus` (discretionary bonus, `PATCH /payroll-entries/:id/bonus`) and `GET /payroll-entries/summary` (employee earnings summary) — **already merged**.
- `Upload` model + `POST /uploads` — merged.
- Frontend: `/rosters`, `/schedules`, `/shifts`, `/my-availabilities`, `/employees`, and newly merged staff screens `/income` (wired to the real `payroll-entries` / `time-logs` services), `/profile`, `/my-shift-history`, task completion + checkout gate. No manager availability page, no manager hours/payroll page.

Still not merged into `develop`:
- `feature/openspec-proposal-expose-manager-availability-view` (Spec 2 — Manager can read branch availability; `AvailabilityService` still hard-codes `employeeId: employee.id`). **Blocking for M2.**

Risks spotted:
- **Timezone (corrected 2026-11-28)**: shift times follow a "floating wall-clock" convention — shop-local time stored in UTC components (`08:00` → `T08:00Z`), rendered with `getUTCHours()`. Generation used `setHours`, correct only on UTC hosts (Railway): on a UTC+7 dev machine 08:00 became 15:00. Fixed by OpenSpec change `2026-11-28-fix-shift-generation-timezone`; no data migration needed. Follow-ups: check-in/out default `new Date()` (real instant, breaks the convention) and week-boundary math in `AvailabilityController`.
- `MasterShiftTemplate` has no weekday dimension — kept that way (user decision 2026-11-28): Tân Tạo's weekend differences (TT-04) are adjusted on the generated week.
- `PayPeriod` has no `branchId`.
- ~~Project instructions described the retired Zalo Mini App repo~~ — replaced by `staffhub-docs/CLAUDE.md` (2026-11-28).

## Sheet → StaffHub domain mapping

| Sheet concept | StaffHub model | Change needed |
|---|---|---|
| Branch (NVL, Tân Tạo — separate file sets, QĐ-32) | `Branch` | none |
| `Khung` tab: Sáng 8–12 / Trưa 12–16 / Tối 16–21:30, định mức 2 | one `MasterShiftTemplate` "Ngày" per branch with one `SubShiftTemplate` per khung | add `requiredHeadcount` (định mức, minimum); `maxAssignments` stays the ceiling. Tân Tạo's weekday differences (TT-04) are not modelled — adjusted on the generated week |
| Exception headcount by time window (CN 10–16 needs 3, QĐ-38) | — | new `CoverageRequirement { branchId, daysOfWeek[], startTime, endTime, minHeadcount }` |
| One day of a week at a branch | `MasterShift` (one per branch per day) | — |
| One khung on a day | `SubShift` | — |
| "Mở đăng ký tuần dd/mm" (QĐ-37) | generate the week's MasterShifts (draft) from templates | new bulk `POST /schedules/weeks` (branch + weekStart) |
| Registration `x` / `10-12` / blank (QĐ-15) | `Availability` (null times = whole khung; custom times = partial) | enable `allowCustomAvailabilityTime` for both branches |
| Registration deadline Saturday (QĐ-19) | `BranchScheduleConfig.availabilityCloseHoursBefore` | enforce on create/update availability |
| `Lưu đăng ký` archive | the `Availability` rows themselves | none (DB keeps history) |
| Lịch kế hoạch cell `Nhật, Nhi` / `Nhật 10-12` (QĐ-16) | `Assignment` per employee per SubShift | add `plannedStartTime / plannedEndTime` (null = khung window) |
| Working two khung in a row (Sáng + Trưa) | two Assignments | none (hours summed per day for display) |
| Trạng thái Nháp / Đã chốt; employees see only Đã chốt (QĐ-26, QĐ-30) | — | add `MasterShift.publishedAt`; employee read path filters `publishedAt != null` |
| Đóng cửa (whole day) / `Nghỉ` (one khung) (QĐ-08, QĐ-34) | — | add `MasterShift.isClosed`, `SubShift.isClosed` (no warning, no hours, shown as "Nghỉ" to employees) |
| Cảnh báo thiếu người | computed | coverage check from `maxAssignments` + `CoverageRequirement` |
| `Quy tắc` tab (hard rules / soft preferences, QĐ-20, QĐ-24, TT-07) | — | rule validator returning warnings (see M2) + per-branch `maxKhungPerDay` |
| `Giờ làm` rows generated at publish, edit Vào/Ra, delete = absent, add unscheduled row, red when deviating (QĐ-10, QĐ-30) | **`TimeLog` per Assignment** (`actualStartTime/actualEndTime`, `multiplier = 1`, `status`), `Assignment.status = ABSENT`, `AttendanceHistory(MANAGER_ADJUST)` | publish auto-creates one TimeLog per Assignment with planned times; manager edits it; add `Assignment.isUnplanned` |
| `Nhân viên` tab: status thử việc/chính thức with effective date, rate per employee with effective date, Ngày nghỉ (QĐ-05, QĐ-06, QĐ-24) | `probationStartDate/officialStartDate`, `EmployeeHourlyRate` | add `Employee.terminationDate` (per branch via `EmployeeBranch` if needed) |
| Tân Tạo ☑ 30k/h and ☑ PC 20k per row (TT-06) | `TimeLog` / `PayrollEntry.bonus` | `TimeLog.rateOverride Decimal?` + `TimeLog.allowance Decimal?`; preset amounts in branch config; payroll generation uses them |
| OT = same rate, multiplier 1 (QĐ-07) | `TimeLog.multiplier` | always 1 for now (D4) |
| `Lương tháng`: live hours × rate, chênh lệch, total (QĐ-10, QĐ-24) | `PayPeriod` + `PayrollEntry` (finalized pay) | add live manager view `GET /time-logs/summary?branchId&from&to` (before entries exist); pay periods need `branchId` |

## Milestones (manager-first)

### M0 — Prerequisites (first)
1. Merge `expose-manager-availability-view` — already based on `develop` tip, unit tests 368/368 green, tsc clean for its files (verified 2026-11-28); e2e + reseed of Manager grants still to run against a DB.
2. ~~Decide on earnings summary~~ — merged; M3/M4 now build on its `TimeLog → PayrollEntry` pipeline instead of a parallel calculation.
3. ✅ Timezone-independent shift generation — `fix/shift-generation-timezone`, archived as OpenSpec change `2026-11-28-fix-shift-generation-timezone` (spec `shift-time-convention`).
4. **Merge frontend `feature/expose-manager-availability-view`** (corrected 2026-11-28 — earlier note said spec-01 was not done; it is implemented on this unmerged branch). Based on `develop` tip, `tsc` clean. Contains spec-01 (Đăng ban uses `/availability`, fixes the employee 403), the frontend side of spec-02, and spec-03 (`/availabilities` card-list screen + registered-employee badge in `/rosters`). Merge **after** the backend spec-02 branch is merged and deployed. The spec-03 card list is fine as an interim screen; P2/P3-FE later turns it into the weekly grid.
5. Frontend nav: `/availabilities` entry points to a page that doesn't exist; `/rosters` is gated on subject `Roster` (no such permission) — fix as part of P2/P3-FE.
6. ✅ Project-level instructions rewritten — `staffhub-docs/CLAUDE.md` (2026-11-28).

### M1 — Branch scheduling config (backend + frontend)
- `requiredHeadcount` on khung; `CoverageRequirement`; `BranchScheduleConfig.maxKhungPerDay` (Tân Tạo pay presets moved to M4/P5). No weekday templates.
- `Employee.terminationDate`.
- Seed/import NVL + Tân Tạo templates, employees, rates from the sheets.
- Frontend: edit khung (định mức) + coverage requirements on the branch settings screen.

### M2 — Weekly scheduling loop (core of the Manager role)
1. **Mở đăng ký tuần** — `POST /schedules/weeks { branchId, weekStart }` generates 7 draft MasterShifts from the branch template (idempotent; skips existing days); the manager then fixes weekday differences on the draft (Tân Tạo T7/CN).
2. **Employees register** on the draft SubShifts (existing `/my-availabilities` once the frontend availability branch is merged, partial times enabled; include spec-04's branch-membership check on `POST /availability`).
3. **Manager availability matrix** — employee × day × khung grid (like `Lưu đăng ký`), cells show `x` / `10-12` / empty.
4. **Draft roster on a weekly grid** (like `Lịch kế hoạch`): click a cell → pick from registered employees (registered ones first, partial window pre-filled into `plannedStart/End`), anyone else still allowed.
5. **Live warnings** from a rule validator — `GET /schedules/weeks/:weekStart/validation?branchId=`:
   - hard: assigned outside registered availability/window; probation employee without an official employee overlapping their whole window; more than `maxKhungPerDay`; employee past `terminationDate`; below `maxAssignments`/`CoverageRequirement`.
   - soft: prefer continuous Sáng+Trưa; hours fairness (show per-employee weekly hours).
   - warnings never block (Spec 3 non-goal: no hard filter).
6. **Đóng cửa / Nghỉ** toggles on day / khung.
7. **Chốt lịch** — `POST /schedules/weeks/:weekStart/publish?branchId=` sets `publishedAt`; employees' `/my-calendars` shows only published days. Editing after publish is allowed and audited.

### M3 — Actual hours adjustment (replaces `Giờ làm`)
- Reuses the merged `TimeLog` model so the staff `/income` screen keeps working unchanged.
- **Chốt lịch creates one `TimeLog` per Assignment** with `actualStart/End = planned`, `multiplier = 1`, `status = VERIFIED`, `verifiedBy = publishing manager` — exactly QĐ-30 ("lúc chốt sinh sẵn dòng Giờ làm"). Re-publishing syncs TimeLogs for added/removed/changed assignments that the manager has not edited yet.
- Manager screen per week/day: every row with Planned in/out and Actual in/out.
- Actions: edit actual times (OT / late / early), mark absent (`Assignment.status = ABSENT`, TimeLog → `REJECTED`), add unscheduled worker (`Assignment.isUnplanned = true` + TimeLog), each writes `AttendanceHistory(MANAGER_ADJUST)` + audit log.
- Deviation flag + hours delta per row (red in UI) — same as `Chênh so lịch chốt`.
- No employee check-in/out (D3); check-in endpoints stay untouched for later (when added, check-in/out would write the same TimeLog).

### M4 — Monthly payroll (replaces `Lương tháng`)
- Live manager summary `GET /time-logs/summary?branchId&from&to`: per employee hours, delta vs plan, estimated amount (same formula as `PayrollEntryService.generate`, one shared helper).
- `PayPeriod.branchId` (branches are paid separately, QĐ-32); month-end: generate `PayrollEntry` → staff see it in `/income`.
- **Gap to fix:** `generate()` skips TimeLogs that already have an entry, so a correction after generation is never reflected → add "recalculate" for `OPEN` periods (delete + regenerate entries of edited TimeLogs).
- Tân Tạo: `TimeLog.rateOverride` / `TimeLog.allowance` used by the generator. D4 items (OT multiplier ≠ 1, tam suất) stay out; the existing discretionary `bonus` remains available.
- Frontend manager payroll page: month picker, totals row, table per employee, drill-down to M3 rows, "Chốt lương tháng" button (generate entries).

### M5 — Later
- Auto-suggest roster (rule-based or Claude API using the same validator). Until then the manager drafts by hand in StaffHub or keeps using Claude on the sheet during the parallel run.
- Employee check-in/out, OT approval, tam suất bonus (D4).

## Migration & parallel run (1 month)

- **Import script** (backend `scripts/`): sheets → branches, templates, employees, rates, Oct–Nov 2026 assignments with actual times. Oct 2026 data is the **golden fixture**: StaffHub's payroll summary must reproduce the sheet's monthly totals (QĐ-23 already reconciled them with manual sums).
- **Parallel run**: run the whole weekly loop in StaffHub while the sheet stays the payroll source of truth; compare `Lương tháng` vs `/payroll/summary` every week; log differences as bugs.
- **Cutover** after one full month with zero unexplained payroll differences; sheets become read-only archive.

## Open items carried over from the sheets
- QĐ-22: most employees have no hourly rate yet → must be filled before payroll parity can be tested.
- QĐ-21: confirm Xuyến's probation → official date.
