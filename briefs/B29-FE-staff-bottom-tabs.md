# B29 Staff navigation: bottom tab bar with 4 sections

Status: ready (Q1–Q5 answered by Huy 2026-12-05, "đơn giản ít phức tạp trước") — after #36; backend B32 before Nhiệm vụ ships
Repo(s): frontend
Owner: Pippo · Source: frontend `CLAUDE.md` "App Structure — Staff Navigation (4 sections)" and
"Screen Specifications"; request from Pippo 2026-12-05 (split out of #36).

## Why

Staff use StaffHub on their phones. Today they get **7 separate menu entries** from a sidebar built for
managers: Tổng quan (`/`, still grey placeholders, #21), Đăng ký ca (`/my-availabilities`), Xem lịch ca
(`/my-calendars`), Lịch sử ca (`/my-shift-history`), Điểm danh (`/attendanceTracking`), Thu nhập
(`/income`), Cá nhân (`/profile`). Fix #36 (`bugfix/mobile-navigation`, not merged yet) only adds a top
bar + menu button so every page is reachable on a phone. The intended staff app is 4 sections in a bottom
tab bar, answering at a glance "Hôm nay tôi có làm không? Mấy giờ? Tôi được bao nhiêu tiền?".

## Code check (2026-12-05, frontend `origin/develop` @ `8b8d80a`)

- Staff routes live in `GENERAL_ROUTES` (`src/constants/routes.ts`), shown to everyone; manager routes are
  gated on a write permission (B15). The dashboard layout uses the shadcn sidebar; #36 adds `app-header.tsx`.
- `/` is a placeholder (three grey cards). `/attendanceTracking` holds today's shift card, task completion
  and the check-out gate, but employee check-in/out is off for now (D3).
- `/my-calendars`, `/my-availabilities/[id]`, `/my-shift-history` are separate pages sharing the weekly
  layout; `/income` already has its own tabs; `/profile` exists.

## Scope

1. On phone widths (< 768 px) a **fixed bottom tab bar** with **Lịch ca / Nhiệm vụ / Thu nhập / Cá nhân**,
   only for accounts **without any manager/admin permission** (Q5), active tab highlighted, safe-area padding; the #36 menu button stays for other pages.
   On desktop the same sections appear in the sidebar (CLAUDE.md).
2. **Lịch ca** = one page with inner tabs **"Lịch của tôi" / "Đăng ký ca" / "Đã làm"** (Q3): my schedule (`/my-calendars` content), register
   (`/my-availabilities` content), history (`/my-shift-history` content). Old URLs keep working
   (redirect to the right inner tab) so links and bookmarks don't break.
3. **Thu nhập** = today's `/income`; **Cá nhân** = today's `/profile`.
4. **Nhiệm vụ** = a plain list of the staff member's tasks **for today** (Q1/Q2): tasks of their own sub shifts
   (dedicated) and of their master shift (shared), each with title, khung and a "Xong" button
   (`POST /tasks/:id/complete`, no evidence, no note); completed ones ticked. No shift card, no clock, no
   check-in/out, no checkout gate (D3). Empty state "Hôm nay bạn không có nhiệm vụ nào". Data with existing
   endpoints: own `GET /assignments` for today → `GET /tasks?subShiftId=` / `?masterShiftId=` (a few calls).
   Known limit: a completion cannot be undone (no API); a dedicated "my tasks" endpoint can come later.
5. Staff land on **Lịch ca → Lịch của tôi** (current week, today highlighted) after login (Q4); the Tổng quan
   placeholder is no longer shown to staff.
6. Vietnamese labels with icons; 390 px; no API change.

## Out of scope

New content inside the sections (team schedule B24, draft label B23, income changes); manager/admin
navigation (keeps #36's sidebar + menu); check-in/out (D3).

## Acceptance (made-up names)

- An (staff) logs in on a phone → lands on the page of Q4, bottom bar shows the sections of Q1, no sidebar.
- Tapping Lịch ca → inner tabs; "register" tab = today's Đăng ký ca content; an old link to
  `/my-availabilities/…` opens the same tab.
- Tapping Thu nhập / Cá nhân shows today's pages; the active tab is highlighted; the browser back button works.
- On a 1280 px screen An sees the same sections in the sidebar, no bottom bar.
- A manager on a phone gets the behaviour of Q5.

## Decisions implemented

Frontend `CLAUDE.md` staff navigation; D3 (no check-in now); QĐ-26 (weekly view for staff).

## Decisions (Huy, 2026-12-05)

- **Q1/Q2** 4 tabs as in `CLAUDE.md`; Nhiệm vụ is only today's task list (no shift card, no check-in).
- **Q3** Inner tabs "Lịch của tôi" / "Đăng ký ca" / "Đã làm".
- **Q4** Landing = Lịch ca → Lịch của tôi.
- **Q5** Bottom bar only for accounts without manager/admin permissions.

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — How many tabs now?** (a) **3 tabs: Lịch ca / Thu nhập / Cá nhân**, add Nhiệm vụ when check-in/out
  comes back (**recommended**: D3 turned check-in off and the shop's sheets have no task list, so a
  Nhiệm vụ tab would be nearly empty); (b) the 4 tabs of `CLAUDE.md` now.
- **Q2 — If 4 tabs, what is in Nhiệm vụ?** Today's shift card + tasks from `/attendanceTracking`, without the
  check-in button (**recommended if Q1 = b**). Skip if Q1 = a.
- **Q3 — Labels of the Lịch ca inner tabs.** `CLAUDE.md` says "Bản biểu / Đăng ban / Bản ký", which read
  oddly in Vietnamese. Use **"Lịch của tôi" / "Đăng ký ca" / "Đã làm"** (**recommended**, matches today's
  menu words and the copy guide), or keep the CLAUDE.md words?
- **Q4 — Staff landing page.** Lịch ca → "Lịch của tôi", current week, today highlighted (**recommended**:
  answers "hôm nay tôi làm ca nào?" immediately); drop the Tổng quan placeholder for staff (#21 stays for
  managers). Or keep a Tổng quan/home page for staff?
- **Q5 — Who gets the bottom bar?** Only accounts without manager/admin permissions; managers who also work
  shifts keep the sidebar + menu and reach the staff pages from it (**recommended**, one navigation per
  person). Or everyone with an employee profile on a phone?

## Depends on

#36 `fix-mobile-navigation` merged (same layout files). Backend **B32** (staff can only complete tasks as
themselves) merged before the Nhiệm vụ tab ships. Best after B23 and P3-FE (Pippo's current queue).

## API impact

None.
