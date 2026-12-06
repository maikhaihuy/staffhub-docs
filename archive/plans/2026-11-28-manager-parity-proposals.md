# OpenSpec proposal briefs — Manager sheet parity (2026-11-28)

Companion to [`2026-11-28-manager-sheet-parity.md`](../../plans/2026-11-28-manager-sheet-parity.md). Each brief is an input for
`/opsx:propose` in the named repo. Claude Code should re-read the actual source before writing
the full proposal (ways-of-working rule). Order = build order.

---

## P0 — `fix-shift-generation-timezone` (backend)
- **Why:** `combineDateAndTemplateTime()` uses `Date#setHours` → wrong times on a UTC host.
- **What:** combine `workDate` + template `@db.Time` explicitly in `Asia/Ho_Chi_Minh` (single helper, reused by every generator in this plan). Unit tests for 08:00 and 21:30 on a UTC process (`TZ=UTC`).
- **Depends:** nothing. Blocks P2.

## P0b — `spec-01-fix-employee-availability-registration` (frontend) — ✅ implemented, not merged
- Corrected 2026-11-28: implemented on frontend branch `feature/expose-manager-availability-view` (OpenSpec changes `2026-09-07-spec-01-…`, `2026-09-08-spec-02-…` archived on the branch, `spec-03-manager-availability-scheduling-ui` still open there). `tsc` clean on that branch.
- **Action:** merge after the backend `feature/openspec-proposal-expose-manager-availability-view` is merged and deployed. Blocks P2.

## P1 — `add-branch-staffing-requirements` (backend) — 🛠 implemented 2026-11-28 (`605c833`), DB checks pending
- OpenSpec change on branch `feature/add-branch-staffing-requirements` (`1672335`): proposal, 4 spec deltas, design, tasks — `openspec validate` passes. Next: `/opsx:apply`.
- Decisions taken with the user (2026-11-28): định mức = new `requiredHeadcount` (minimum), `maxAssignments` stays the ceiling; CN 10–16 ≥ 3 = new `CoverageRequirement` table; `Employee.terminationDate`; no real data in seed (P6 import), one NVL-like demo config only; **no weekday templates** — one template serves every day of a branch, Tân Tạo's weekend differences (TT-04) are adjusted on the generated week (P2).
- Scope: `requiredHeadcount` on sub shift templates/sub shifts (copied by generation), `/coverage-requirements` CRUD (branch-scoped writes), `BranchScheduleConfig.maxKhungPerDay`, `Employee.terminationDate`.
- Moved out: Tân Tạo pay presets (30k/h, PC 20k) → P5.

## P1-FE — `branch-schedule-settings-ui` (frontend)
- Branch settings: edit khung (time, định mức); coverage requirements table; max khung/day; Tân Tạo presets.
- Employee form: termination date.

## P2 — `weekly-schedule-lifecycle` (backend) — QĐ-19, QĐ-26, QĐ-30, QĐ-34, QĐ-37
- `MasterShift.publishedAt DateTime?`, `MasterShift.isClosed Boolean @default(false)`, `SubShift.isClosed Boolean @default(false)`.
- `Assignment.plannedStartTime / plannedEndTime DateTime?` (must lie inside the SubShift window; null = whole khung).
- `POST /schedules/weeks { branchId, weekStart }` — generate the 7 days from the branch template (`masterShiftTemplateId` in the body when the branch has more than one active template; idempotent, skip existing days); unpublished. Manager then adjusts weekday differences (e.g. Tân Tạo T7 no Tối, CN no Chiều) on the draft.
- `GET /schedules/weeks/:weekStart?branchId=` — one payload for the grid: days → khung → assignments + availabilities + flags.
- `POST /schedules/weeks/:weekStart/publish?branchId=` — sets `publishedAt` on all days; audit log.
- `PATCH /master-shifts/:id/closed`, `PATCH /sub-shifts/:id/closed`.
- Employee read paths (`/master-shifts`, `/assignments`, calendar endpoints) return only published days for Employee role; Manager sees drafts.
- Availability create/update rejected after `availabilityCloseHoursBefore` (Saturday deadline) — Manager can still edit.
- Availability create rejects a SubShift outside the employee's branches (spec-04, [`proposals/spec-04-availability-branch-membership-check.md`](../proposals/spec-04-availability-branch-membership-check.md), still not done).
- `POST /assignments` from an Availability with custom times copies them into `plannedStart/End`.
- **Depends:** P0, P1, merged `expose-manager-availability-view`.

## P3 — `schedule-rule-validation` (backend) — QĐ-15, QĐ-20, QĐ-24, QĐ-38, TT-07
- `GET /schedules/weeks/:weekStart/validation?branchId=` → `{ level: 'hard'|'soft'|'info', code, date, subShiftId?, employeeId?, message (vi) }[]`.
- Hard: `NOT_REGISTERED`, `OUTSIDE_REGISTERED_WINDOW`, `PROBATION_WITHOUT_OFFICIAL` (an official employee present for the probation employee's whole window; probation by `probationStartDate ≤ date < officialStartDate`), `MAX_KHUNG_PER_DAY`, `TERMINATED`, `UNDER_CAPACITY` (per SubShift), `UNDER_COVERAGE` (min concurrent headcount in each CoverageRequirement window), `OVER_CAPACITY`.
- Soft: `SPLIT_MORNING_NOON` (prefer Sáng+Trưa together), weekly hours per employee (fairness) as `info`.
- Closed days/khung produce no warnings. Pure function over the week payload → easy unit tests built from real sheet weeks.

## P2/P3-FE — `manager-weekly-scheduling-ui` (frontend) — replaces Spec 3's card list
- New `/schedules/week` (or rework `/rosters`): branch tabs + `WeekNavigator`; status chip Nháp / Đã chốt; actions "Mở đăng ký tuần", "Chốt lịch".
- Tab **Đăng ký**: employee × (day × khung) matrix, `x` / `10-12` / empty, read-only.
- Tab **Lịch**: day rows × khung columns (like `Lịch kế hoạch`); cell = chips `Tên` or `Tên 10-12`; click → picker with registered employees first (badge + their window), others below; edit planned window; toggles Đóng cửa / Nghỉ.
- Warnings panel + inline cell markers from P3; per-employee weekly hours footer.
- Vietnamese copy, desktop-first is fine for Manager but must work on a phone.

## P4 — `manager-actual-hours-adjustment` (backend + frontend) — QĐ-04, QĐ-10, QĐ-17, QĐ-30
- Builds on the merged `TimeLog` pipeline (staff `/income` already reads it).
- Publish (P2) creates one `TimeLog` per Assignment: actual = planned window, `multiplier = 1`, `VERIFIED`, `verifiedBy` = publisher; re-publish syncs untouched rows.
- Backend: `PATCH /time-logs/:id/adjust { actualStartTime?, actualEndTime?, absent? }` (absent → `Assignment.status = ABSENT`, TimeLog `REJECTED`), `POST /assignments/unplanned { employeeId, subShiftId, actualStartTime, actualEndTime }` (`isUnplanned = true` + TimeLog), all writing `AttendanceHistory(MANAGER_ADJUST)` + audit log; only on published days.
- **Authorization:** Manager's `time-logs` and `attendance-history` grants are still unconditioned (`OPERATIONAL_SUBJECTS` in `prisma/seed.ts`) — branch-scope them here (`assignment: { is: { subShift: { is: { masterShift: { is: { branchId: { in: '$managedBranches' } } } } } } }`), same pattern as `expose-manager-availability-view`, before managers start editing hours.
- Frontend `/work-hours`: date range filter, rows grouped by day (like `Giờ làm`), columns Khung / Nhân viên / Dự kiến / Thực tế / Số giờ / Chênh; deviating rows red; add-row button.
- Check-in/out endpoints untouched (D3).

## P5 — `monthly-payroll-summary` (backend + frontend) — QĐ-06, QĐ-07, QĐ-10, QĐ-24, TT-06
- `TimeLog.rateOverride Decimal?`, `TimeLog.allowance Decimal?` (Tân Tạo ticks), honored by `PayrollEntryService.generate`; preset amounts `BranchScheduleConfig.rateOverrideAmount` / `allowanceAmount` (moved here from P1).
- `GET /time-logs/summary?branchId&from&to` → live per-employee hours, delta vs plan, estimated amount (shared pay helper with `generate`); missing rate → warning, amount 0 (same as sheet today).
- `PayPeriod.branchId`; "recalculate" for `OPEN` periods so post-generation corrections are reflected (today `generate()` skips TimeLogs that already have an entry).
- No OT multiplier ≠ 1, no tam suất (D4); existing discretionary `bonus` unchanged.
- Frontend manager `/payroll`: month picker, totals row, table per employee, drill-down to P4 rows, "Chốt lương tháng".
- **Acceptance:** importing Oct 2026 data reproduces the sheet's `Lương tháng` hours per employee exactly.

## P6 — `import-sheet-history` (backend script)
- `scripts/import-sheets/`: reads exported CSVs of tabs `Nhân viên`, `Khung`, `Lịch kế hoạch`, `Giờ làm`, `Lưu đăng ký` per branch; parses QĐ-16 cell syntax (`Tên`, `Tên 10-12`, `:30`); creates employees, rates, published weeks, assignments with actual times.
- Idempotent (re-runnable during the parallel month to sync new weeks), dry-run mode with a diff report.
