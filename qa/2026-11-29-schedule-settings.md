# QA 2026-11-29 — P1-FE schedule settings, định mức, ngày nghỉ việc (`develop` + local B15 fix)

Tested as: Admin (`settings`), Manager (`0900000009` "Quản lý Dev (test)", manages DEV only),
Employee (`0900000001` "Nhân viên Dev"); desktop 1280px, mobile 390px for Employee.
Checklist: `staffhub-frontend/openspec/changes/archive/2026-11-29-branch-schedule-settings-ui/tasks.md` §5.

**Environment.** Frontend `localhost:3016` served from the local working copy, which was on
`bugfix/staff-sees-manager-nav` = `develop` (`9b29306`) + `b64f04e` (B15 nav fix), not on plain
`develop`. Backend `localhost:3001` on `develop`. The B15 commit only touches the
`/availabilities` and `/employees` nav entries, so it doesn't affect the P1 results below.
Tested with Playwright on Huy's Mac. The desktop app's built-in browser blocks requests from
:3016 to :3001, so the app can't log in there.

## Passed
- **5.2 Manager sidebar**: "Ca đăng ký / Lịch làm việc / Khung ca / Cấu hình lịch" are shown;
  `/shifts`, `/shifts/2` and `/rosters` render (no "Không có quyền truy cập").
- **5.2 Manager `/schedule-settings`**: exactly one tab, "Chi nhánh Dev" (token
  `managedBranches: [1]`).
- **Config create on first save** (Admin, NVL had no config, GET → 404): the hint text is
  "Chi nhánh chưa có cấu hình - lưu lần đầu sẽ tạo mới."; Save sends
  `POST /branch-schedule-configs {"branchId":40,"maxKhungPerDay":2,"allowCustomAvailabilityTime":false}`;
  toast "Đã lưu cấu hình"; the value persists after reload.
- **Config update**: `PATCH /branch-schedule-configs/:id` with `maxKhungPerDay: 3` and the
  checkbox; clearing the field sends `maxKhungPerDay: null` and reloads empty. Same as Manager
  on DEV (`PATCH …/47`). Save is disabled until something changes.
- **Coverage add** "CN 10:00–16:00 ≥ 3": `POST /coverage-requirements` with `daysOfWeek: [0]`,
  `startTime: "1970-01-01T10:00:00.000Z"`, `endTime: "1970-01-01T16:00:00.000Z"`,
  `minHeadcount: 3`; the list shows "CN · 10:00–16:00 · ≥ 3 người"; toast "Đã thêm định mức".
  Passed as Admin (NVL) and Manager (DEV).
- **Coverage validation** (nothing sent): no day → "Chọn ít nhất 1 ngày", empty times →
  "Nhập giờ bắt đầu" / "Nhập giờ kết thúc", 16:00–10:00 → "Giờ kết thúc phải sau giờ bắt đầu"
  under "Đến", min 0 → "Ít nhất 1 người". Chips expose `aria-pressed`.
- **Coverage edit**: the form is pre-filled; adding T2 + T7 and setting 09:00–17:30 ≥ 4 sends
  `PATCH … daysOfWeek: [0,1,6]`, and the list shows "T2, T7, CN · 09:00–17:30 · ≥ 4 người".
- **Coverage delete**: the confirm reads `Xoá định mức "…"?`; Cancel keeps the item; OK sends
  `DELETE` → 204, toast "Đã xoá định mức", and the empty state "Chưa có định mức nào." appears.
- **Link** "Xem khung ca của chi nhánh" → `/shifts?branchId=1`.
- **Định mức**: labels are "Định mức (tối thiểu)" / "Tối đa (tuỳ chọn)". Định mức 3 + tối đa 2 →
  "Định mức không được lớn hơn số tối đa" on Định mức and nothing is sent. 0 → "Ít nhất 1".
  Payloads: 2/3 → `requiredHeadcount:2,maxAssignments:3`; empty/3 → `null,3`; 2/empty → `2,null`.
  The khung row shows "Định mức 2 · tối đa 3" / "tối đa 3" / "Định mức 2". Passed as Admin and
  Manager.
- **Ngày nghỉ việc**: the field appears in both create and edit; 15/12/2026 sends
  `terminationDate: "2026-12-15"` (no badge, future date); 29/11 (today) and 01/11 show the
  "Đã nghỉ" badge; clearing sends `terminationDate: null` and removes the badge. Passed as Admin
  and Manager.
- **5.3 Admin**: tabs "Chi nhánh Dev" and "Soli 12 - Nguyễn Văn Luông" (all branches).
- **5.5 Employee**: no "Khung ca / Lịch làm việc / Cấu hình lịch" in the sidebar; `/shifts`,
  `/shifts/2`, `/rosters` and `/schedule-settings` each show "Không có quyền truy cập — Bạn không
  có quyền truy cập trang này." (desktop and 390px).
- An expired access token (2 min) gives a 401, then a silent refresh and retry, so the user sees
  no error.

## Bugs

### QA-2026-11-29-1 No navigation at all on mobile width   Severity: major (not P1, existing before it)
Where: every dashboard page, width < 768px   As: Employee (and every role)
Steps: 1. Open the app at 390×844 (mobile) and log in as `0900000001`. 2. Look for a menu.
Expected: a header with a menu (sidebar trigger) button. Staff use phones (mobile-first).
Actual: no header, no sidebar trigger and no sidebar element in the page. The only way to change
pages is typing a URL. The home page shows only grey skeleton cards (still after 10 s).
Evidence: `qa/evidence/2026-11-29-schedule-settings/employee-mobile-home-10s.png`,
`employee-mobile-schedule-settings-403.png`. Note for Pippo: `src/app/(dashboard)/layout.tsx`
renders no `SidebarTrigger`.

### QA-2026-11-29-2 "Tối đa số khung / người / ngày" shows the browser's own error, not a Vietnamese one   Severity: minor
Where: `/schedule-settings` › Cấu hình chung   As: Admin
Steps: 1. Enter `0` (or `1.5`). 2. Click "Lưu".
Expected: an error under the field in Vietnamese, like the coverage dialog ("Ít nhất 1 người").
Actual: nothing is sent (correct), but the only feedback is the browser tooltip in the browser's
language ("Value must be greater than or equal to 1."). The field is not marked invalid
(`aria-invalid="false"`).

### QA-2026-11-29-3 Leftover English strings near the P1 screens   Severity: polish
Where / As: Admin, Manager
- "Sửa khung" dialog, Việc cần làm row: button "Add".
- Every dialog's close button has the accessible name "Close".
- Login toasts: "Login successful!" / "Login failed" (not P1).

### QA-2026-11-29-4 Icon-only buttons have no accessible name or tooltip   Severity: polish
Where: `/shifts/[id]` (khung "…" menu), `/employees` (row edit + delete)   As: Admin
Steps: hover or read with a screen reader.
Expected: a label such as "Sửa" / "Xoá" / "Tuỳ chọn".
Actual: unnamed `button`. On `/employees` the delete button sits right next to edit and looks
alike; while testing I hit delete by mistake (the native confirm caught it).

## UX suggestions (not bugs)
- Coverage requirements: an exact duplicate (CN 10:00–16:00 ≥ 3 twice) is accepted silently.
  Warn or block it.
- `/schedule-settings`: the selected branch tab resets to the first tab on reload. Keep it in
  the URL (`?branchId=`), as `/shifts` does.
- Naming: the nav says "Khung ca", but the page title is "Loại ca làm việc" and the back link
  reads "Quay lại danh sách loại ca". Pick one term.
- Employee form, "Danh xưng" placeholder "Pé Un" is the name of a real NVL employee. Use a
  neutral example.
- Edit-employee dialog: with unsaved changes, Esc does nothing and there's no ✕. Only
  "Huỷ thay đổi" closes it. That's fine if intended, but the button label says "discard", not
  "close".
- For Blaise (same class as B15): Employee still sees the "Quản trị › Chi nhánh" nav entry.

## Test data left behind (local DB)
- NVL (id 40) now has a branch schedule config (id 59: `maxKhungPerDay: null`,
  `allowCustomAvailabilityTime: true`). It was created by the first-save test. There's no delete
  in the UI.
- Coverage requirements 7 and 8 were created and deleted. Khung "Sáng" (id 1) is restored to
  định mức 2, tối đa empty. DEV config is back to 2. The `terminationDate` of "Test AutoProvision"
  is cleared.
- Manager `0900000009` password was reset by Admin to `QaManager!2911` (Huy approved), because
  its password wasn't documented.
