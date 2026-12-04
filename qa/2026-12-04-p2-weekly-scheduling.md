# QA 2026-12-04 — P2-FE manager weekly scheduling (task 6.4) + P2a / P2b through the UI (`develop`)

Tested as: Manager `0900000009` (manages DEV only), Employees `0900000001` "Nhân viên Dev" and
`0909225202` "Test AutoProvision", Admin `settings`; desktop 1280px and 390px. Playwright on Huy's Mac.
Checklist: `staffhub-frontend/openspec/changes/manager-weekly-scheduling/tasks.md` §6.4.

**Environment.** Frontend working copy at `develop` + `46b1d0b` (chore only); backend `develop`
`e733556` (P2a `8364daa`, P2b `2dc7e48` archived). DB **not** re-seeded.
**Deviation from the script (Huy approved):** branch **DEV** instead of NVL, because there is no
test manager or test staff at NVL, and week **14/12 – 20/12** instead of 07/12, because DEV's week
07/12 was already opened and partly edited. DEV's template has the same khung as NVL (Sáng 8–12,
Trưa 12–16, Tối 16–21:30, định mức 2).

## Passed — P2-FE (6.4)
- **Manager nav / tabs**: "Lịch làm việc" is present and "Ca đăng ký" is gone. `/rosters` shows only
  the "Chi nhánh Dev" tab.
- **Open week**: week 14/12 shows "Chưa mở — Tuần này chưa mở đăng ký." with "Mở đăng ký tuần"
  (no template picker, DEV has one template). After opening: 7 days × 3 khung, "Nháp",
  "Hạn đăng ký: hết Thứ 7 12/12", counters `0/2`.
- **Tab Đăng ký**: "Nhân viên Dev" shows `x` on T2 Sáng and "Test AutoProvision" shows `10-12`; both
  DEV staff have a row.
- **Picker, Mon Sáng**: heading "Xếp ca · T2 14/12 · Sáng", 08:00–12:00; "Đã đăng ký" lists both
  registrants with `x` / `10-12`. On Thu Tối (no registrants) it shows "Chưa có ai đăng ký khung
  này." and both staff under "Chưa đăng ký". An already-assigned person shows "Đã xếp".
- **Assign**: `POST /assignments {"employeeId":27,"subShiftId":164,"availabilityId":71}` → 201,
  counter `1/2`, then `2/2`. ✕ "Bỏ … khỏi ca" → `DELETE /assignments/93` → 200, back to `1/2`.
- **Nghỉ with assignment**: Thu 17/12 Tối with Nhân viên Dev assigned → `PATCH /sub-shifts/175/closed
  {isClosed:true}` → **409**, toast "Khung đã có người, gỡ phân ca trước khi đóng", nothing changes.
  After removing → 200, grey "Nghỉ". "Mở lại" → `{isClosed:false}` → 200.
- **Đóng cửa day**: CN 20/12 day ⋮ "Đóng cửa" → `PATCH /master-shifts/154/closed` → 200; the row
  reads "Đóng cửa".
- **Staff view of closed khung/day**: on `/my-availabilities/1` the employee sees Thu Tối "Nghỉ" and
  every khung of Sunday "Đóng cửa", with no register buttons; all 3 khung per day are present (but
  see bug #46).
- **Chốt lịch**: dialog "Chốt lịch tuần 14/12 – 20/12? / Nhân viên sẽ thấy lịch ngay." →
  `POST /schedules/weeks/2026-12-14/publish?branchId=1` → 200; chip "Đã chốt", banner "Lịch đã chốt —
  thay đổi sẽ hiện ngay cho nhân viên", toast "Đã chốt lịch — nhân viên đã thấy lịch", and the
  "Chốt lịch" button is gone (one-way).
- **After publish**: Test AutoProvision sees T2 Sáng and T2 Tối in `/my-calendars` (week 14/12).
  Removing an assignment afterwards still works (`DELETE /assignments/95` → 200).
- **Hours footer**: "Test AutoProvision · 9,5h" for Sáng + Tối (whole khung, per spec), then
  "· 4h" after removing Tối.
- **Redirect**: `/availabilities?branchId=1` → `/rosters?tab=dang-ky&branchId=1`.
- **Admin**: tabs "Chi nhánh Dev" and "Soli 12 - Nguyễn Văn Luông". NVL week 14/12 shows "Chưa mở".
- **Employee**: no "Lịch làm việc" or "Ca đăng ký" in the menu. `/rosters` and `/availabilities`
  (redirected) show "Không có quyền truy cập".
- **390 px**: the page doesn't scroll sideways (`scrollWidth` 375 = viewport). The Lịch grid
  (541px) and Đăng ký grid (1316px) scroll inside their box (`overflow-x: auto`), with the first
  column `position: sticky; left: 0` staying put after scrolling. The picker opens as a bottom
  drawer. "Mở đăng ký tuần", "Chốt lịch", day/khung ⋮ and "Xếp ca" are all visible.

## Passed — P2a / P2b rules (UI + API)
- **Open week is idempotent**: posting week 14/12 again → 201 with the same 7 day ids (148–154).
  `weekStart = 2026-12-15` → 400 "weekStart phải là thứ Hai (YYYY-MM-DD)". The DEV manager posting
  for NVL → 403 (English message, backend #71).
- **Draft hidden**: before publish, Test AutoProvision's `GET /assignments` returns 0 rows and
  `/my-calendars` shows nothing; after publish both show the shifts.
- **Closed khung**: registering on Thu Tối while "Nghỉ" → 409 "Khung đã nghỉ hoặc ngày đóng cửa,
  không thể đăng ký" (`SHIFT_CLOSED`).
- **Deadline**: registering on the current week (30/11, past its deadline) from the UI → 409 toast
  "Đã hết hạn đăng ký ca của tuần này".
- **Planned window**: assigning Test AutoProvision from the `10-12` registration without times stores
  `plannedStartTime 10:00`, `plannedEndTime 12:00`.

## Not tested
- Deadline boundary (Sat 22:00 → 201, Sun 08:00 → 4xx): it needs clock control.
- Membership (registering on another branch's khung → 403): no other branch has an open week with
  test staff.

## Bugs (GitHub issues)
- frontend [#46](https://github.com/maikhaihuy/staffhub-frontend/issues/46) — QA-2026-12-04-2,
  **major**: "Đăng ký ca" grid puts khung in the wrong rows (Tối in the Trưa row, Tối row empty),
  times cut off. Evidence: `employee-register-week.png`, `employee-closed-khung-day.png`.
- backend [#71](https://github.com/maikhaihuy/staffhub-backend/issues/71) — QA-2026-12-04-3,
  polish: branch-scope 403 message is English.
- frontend #38 (comment): toast "Availability registered"; US-format day dates on
  `/my-availabilities` and `/my-calendars`.
- frontend #44 (comment): no longer reproduces (`/availabilities` retired); suggest closing.

## UX suggestions / questions for Blaise (not bugs)
- Staff can't register a partial window (`10-12`) from the UI. There's no input, even though DEV
  allows custom availability time. In this test the `10-12` registration was made through the API.
- The planned window isn't shown anywhere after assignment: the Lịch chip reads only the name, and
  the staff's `/my-calendars` shows Sáng 08:00 - 12:00. Hours count the whole khung (9,5h instead of
  2h + 5,5h), as the checklist says. Confirm this is intended until P4.
- Lịch grid cells are a `button` with the ✕ and ⋮ buttons nested inside it (nested interactive
  elements). Keyboard and screen-reader users may hit the wrong one.

## Test data left behind (local DB, DEV branch)
- Week 14/12 – 20/12 is opened **and published** (publish is one-way). Sunday 20/12 is closed; Thu
  17/12 Tối was closed and reopened.
- Availabilities 70 (Nhân viên Dev) and 71 (Test AutoProvision, 10–12) on T2 14/12 Sáng. Assignment
  92 (Test AutoProvision, T2 Sáng) is kept; 93, 94 and 95 were removed.
- "Test AutoProvision" (`0909225202`) password reset to `QaStaff!2912` (Huy approved).

Evidence: `qa/evidence/2026-12-04-p2-weekly-scheduling/`.
