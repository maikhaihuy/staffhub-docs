# QA 2026-12-05 — P2b-FE `partial-availability-windows`, tasks §6 (`develop`)

Tested as: Employee `0900000001` "Nhân viên Dev", Employee `0909225202` "Test AutoProvision",
Manager `0900000009` (DEV); desktop 1280px and 390px. Playwright on Huy's Mac.
Checklist: `staffhub-frontend/openspec/changes/partial-availability-windows/tasks.md` §6.

**Environment.** Frontend `develop` `8b8d80a`. Backend `develop` `fde90cd`, which includes B20+B22
(`allowCustomAvailabilityTime` dropped, staff see their own draft assignments, assigned
registrations are locked). The test started only after the backend working copy went back to
`develop` and its Prisma client was regenerated: a stale client gave 500 on
`/schedules/weeks` and `/branch-schedule-configs` (environment only, not a code bug).
Branch DEV; "next open week" = **21/12 – 27/12**, opened for this test. Template today: Sáng định
mức 1, Trưa 2, Tối 1.

## Result: all of §6 passes (6.1 – 6.8). No new bugs.

## Passed
- **6.1** Mon 21/12 Sáng → "Đăng ký" sheet ("Đăng ký · T2 21/12 · Sáng 08:00–12:00", Cả khung /
  Một phần). Vào offers 08:00 … 11:30 in 30′ steps (no 07:00); Ra offers only times after Vào
  (10:30 … 12:00). 10:00–12:00 → `POST /availability {"employeeId":1,"subShiftId":322,
  "startTime":"2026-12-21T10:00:00.000Z","endTime":"2026-12-21T12:00:00.000Z"}` → 201, toast
  "Đã đăng ký ca". The block reads "Đã đăng ký, chờ xếp ca · 10:00 – 12:00 · Thay đổi". The Manager's
  Đăng ký tab shows `10-12` for Nhân viên Dev (and `x` for Test AutoProvision).
- **6.2** Thay đổi opens pre-filled (Một phần 10:00/12:00, Lưu disabled until changed, Huỷ đăng ký
  inside). → Cả khung → `DELETE /availability/181` 200 + `POST /availability` (no times) 201, toast
  "Đã cập nhật đăng ký", the block reads "cả khung". Thay đổi → Huỷ đăng ký → `DELETE` 200, toast
  "Đã huỷ đăng ký", back to "Đăng ký". Registering again 10–12 → 201.
- **6.3** Current week 30/11 – 06/12 (past its deadline; the Manager opened it for this test):
  Đăng ký CN 06/12 Tối → Lưu → `409 REGISTRATION_CLOSED`, toast "Đã hết hạn đăng ký ca của tuần
  này". The line changes to amber (`text-amber-700`) "Đã hết hạn đăng ký tuần này." and all 21
  "Đăng ký" buttons become disabled. Moving to the next week resets the line to "Hạn đăng ký: hết
  Thứ 7 trước tuần làm."
- **6.4** Manager picker on Mon Sáng lists "Nhân viên Dev 10-12" and "Test AutoProvision x". Assign
  → `POST /assignments {…,"availabilityId":183}` 201, chip **"Nhân viên Dev 10-12"**. Also assigned
  to Mon Tối (unregistered) → chip "Nhân viên Dev". Footer **"Nhân viên Dev · 7,5h"**.
- **6.5** Assign the `x` registrant (Test AutoProvision) → chip "Test AutoProvision". "Giờ làm của
  Test AutoProvision" sheet shows "Đăng ký: cả khung". Một phần 10–12 → `PATCH /assignments/175
  {"plannedStartTime":"2026-12-21T10:00:00.000Z","plannedEndTime":"2026-12-21T12:00:00.000Z"}` 200,
  toast "Đã cập nhật giờ làm", chip "Test AutoProvision 10-12". Cả khung → `PATCH … {"plannedStartTime":
  null,"plannedEndTime":null}` 200, chip back to "Test AutoProvision". Footer "Test AutoProvision ·
  4h".
- **6.6** Chốt lịch ("Chốt lịch tuần 21/12 – 27/12? Nhân viên sẽ thấy lịch ngay.") →
  `POST /schedules/weeks/2026-12-21/publish?branchId=1` 200. Nhân viên Dev's `/my-calendars` week
  21/12 shows **"Sáng · 10:00 - 12:00 · Chi nhánh Dev"** and "Tối · 16:00 - 21:30". On
  `/my-availabilities` the khung reads "Đã được xếp ca · 10:00 – 12:00" with no Thay đổi.
- **6.7** `/schedule-settings` (DEV): no checkbox at all on Cấu hình chung. Save sends
  `PATCH /branch-schedule-configs/47 {"maxKhungPerDay":3}`, with no `allowCustomAvailabilityTime`
  (restored to 2 after).
- **6.8** 390px: the staff "Đăng ký" sheet and the manager "Giờ làm" sheet open as bottom drawers
  (`data-vaul-drawer-direction="bottom"`, full width). No page-level horizontal scroll (staff page
  `scrollWidth` 390, manager page 375).

Evidence: `qa/evidence/2026-12-05-partial-availability-windows/`.

## Notes (not bugs)
- Before publish, Nhân viên Dev's `/my-calendars` already shows the draft assignments (B22 / D8). They
  look the same as published ones, with no "Nháp" marking. That marking is B23 (brief ready), not
  this change.
- 6.3 works by design (D6): the week's buttons only lock after the first refused save. Before
  that, a closed week (including past days) looks open.
- The Manager could open the current week 30/11 – 06/12 after its deadline, with past days
  included. That may be intended (late setup). Question for Blaise.
- Still open in frontend #38: US-format day dates ("12/21/2026", "12/5/2026").

## Test data left behind (local DB, DEV branch)
- Week 21/12 – 27/12 opened **and published**. Mon 21/12: Nhân viên Dev assigned Sáng (10–12, from
  availability 183) and Tối; Test AutoProvision assigned Sáng (cả khung, availability from 6.4/6.5).
- Week 30/11 – 06/12 opened (draft, no assignments) for 6.3.
- DEV `maxKhungPerDay` unchanged (2).
