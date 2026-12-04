# QA 2026-12-04 — retest "Đăng ký ca" menu 404 (`develop` @ `4500ca7`)

Tested as: Employee (`0900000001`), desktop 1280px, Playwright on Huy's Mac.
Follow-up to `qa/2026-12-04-b15-staff-nav.md` ("Not B15, already fixed on `develop`").
Frontend working copy is now on `develop` (`4500ca7`, contains `2004926`).

## Passed
- Clicking "Đăng ký ca" in the sidebar opens `/my-availabilities/1` (the employee's own page), not
  404. Heading "Đăng ký ca", help text in Vietnamese, no failed requests.
- Week picker "Tuần trước / Tuần này / Tuần sau" works. Next week (7/12/2026 - 13/12/2026) lists
  the khung with "Đăng ký" buttons, and the existing registration (availability 69, Sat 12/12 Sáng)
  shows "Huỷ đăng ký".
- Evidence: `qa/evidence/2026-12-04-b15-staff-nav/employee-menu-dang-ky-ca-retest.png`.

## Bugs
- None new. Still open from before: the day dates under each weekday are US format ("12/7/2026")
  while the range above uses "7/12/2026" — already listed in frontend #38 (comment of 2026-12-04).
