# QA 2026-12-05 — retest frontend #46 "Đăng ký ca" grid (`develop` @ `9345e33`)

Tested as: Employee `0900000001`, desktop 1280px and 390px. Playwright on Huy's Mac.
Fix commits: `867c66b` (one grid row per khung) and `9345e33` (scroll inside the box at 390px).

## Passed
- `/my-availabilities/1`, weeks 07/12 and 14/12 (DEV): one row per khung in time order, Sáng
  08:00 – 12:00, Trưa 12:00 – 16:00, Tối 16:00 – 21:30. Each day shows exactly one card per row. Times
  are written in full in the row label and are no longer cut off.
- States show in the right cell: "Nghỉ" (07/12 Mon Sáng), "Đã đăng ký, chờ xếp ca" + "Huỷ đăng ký"
  (12/12 Sáng), "Đã được xếp ca" (14/12 Mon Sáng, published), and "Đóng cửa" on all three khung of a
  closed day (13/12, 20/12).
- Clicking "Đăng ký" in the Tue 15/12 / Trưa cell sends `subShiftId 168`, which is Trưa 15/12
  12:00–16:00 (→ 201). The registration was removed again (availability deleted, 200).
- 390px: the page doesn't scroll sideways (`scrollWidth` 390). The grid (880px) scrolls inside its box,
  and the khung label column stays pinned (`position: sticky`, same x before and after scrolling).

Evidence: `qa/evidence/2026-12-05-issue-46-retest/` (`w1412-desktop.png`, `w0712-desktop.png`,
`w1412-390.png`).

## Result
#46 is fixed. With this, **P2-FE task 6.4 passes**. The two "→ P2b-FE" notes in
`qa/2026-12-05-p2-fe-6.4.md` (partial-window registration, planned window display) stay open for
P2b-FE, as decided.

## Still open, not blocking
- The toast after "Đăng ký" is still "Availability registered", and day dates are US format
  ("12/14/2026"): frontend #38.
