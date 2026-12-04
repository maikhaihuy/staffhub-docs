# P2b-FE Partial windows (`10-12`) for staff registration and the manager's roster

Status: ready (Q1–Q3 answered by Huy 2026-12-04) — next: Pippo; then backend B20 for Ben
Repo(s): frontend
Owner: Pippo · Builds on backend P2b `availability-deadline-and-planned-window` (merged, archived `2dc7e48`)
and frontend P2-FE `manager-weekly-scheduling` (merged `c05f7f6`).

## Why

QĐ-15 / QĐ-16: staff register `x` (whole khung) **or a part of it** (`10-12`), and the plan shows
`Nhật 10-12` when someone works only part of a khung (also QĐ-38: the 3rd person on Sunday Sáng
works `10-12`). Quin's P2-FE test (2026-12-04) found:

1. Staff **cannot register a part of a khung** in the UI — the `10-12` registration had to be made
   through the API. (Not covered by any brief so far: spec-01 only fixed the 403. BA gap.)
2. After assigning, the **planned window is shown nowhere**, and the hours footer counts the whole
   khung (Sáng 10–12 + Tối = 9,5 h instead of 7,5 h). P2-FE was built before P2b and said "whole
   khung for now" — this brief finishes it.

## Code check (2026-12-04)

- Backend: `POST/PATCH /availability` accept `startTime/endTime` (both or neither, inside the khung);
  `POST/PATCH /assignments` accept `plannedStartTime/plannedEndTime` (both or neither, inside the khung;
  `null` for both on PATCH clears); created from an availability with a window and no times → window
  copied. Assignment responses and the week payload's assignment entries carry the planned times.
  Errors carry `details.code`: `REGISTRATION_CLOSED` (409), `SHIFT_CLOSED` (409), `BRANCH_NOT_MEMBER` (403).
- Backend does **not** check `BranchScheduleConfig.allowCustomAvailabilityTime` (seed sets it `true`);
  staff cannot read the registration deadline (`/schedules/weeks` is Manager/Admin only).
- Frontend: `features/availability/schemas.ts` already has optional `startTime/endTime`, but
  `/my-availabilities/[id]` only offers "Đăng ký" / "Huỷ đăng ký" for the whole khung. The week
  screen (`features/weekSchedule`) ignores `plannedStartTime/plannedEndTime`.

## Scope

1. **Staff registration** (`/my-availabilities/…`): per khung, "Đăng ký cả khung" or "Một phần"
   → choose Vào / Ra (Q1) inside the khung; an existing registration shows `x` or `10-12` and can be
   changed (PATCH) or withdrawn (DELETE). Vào / Ra are two dropdowns in 30-minute steps limited to the
   khung (Q1). Always offered, for every branch (Q3).
2. **Staff error messages**: show the API's Vietnamese message for `REGISTRATION_CLOSED`,
   `SHIFT_CLOSED`, `BRANCH_NOT_MEMBER`; after `REGISTRATION_CLOSED` the week's buttons are disabled.
   A fixed line "Hạn đăng ký: hết Thứ 7 trước tuần làm" above the week (Q2).
3. **Manager Tab Lịch**: chip shows `Tên` or `Tên 10-12` (QĐ-16 format, `:30` for half hours).
   Picker: picking a registrant with a window pre-fills it (API copies it); the manager can set or
   change a window for anyone (e.g. QĐ-38 third person `10-12`) and clear it back to whole khung
   (PATCH with `null`).
4. **Hours footer** = planned window when set, else whole khung.
5. **Staff `/my-calendars`**: own shift shows `Sáng 10:00–12:00` when a planned window is set.
6. **Remove the "allow custom time" setting** from the branch schedule settings screen
   (`features/branchScheduleConfig`: form field, schema, default) and stop sending
   `allowCustomAvailabilityTime` (Q3). Must merge **before** backend B20 drops the field — the backend
   rejects unknown fields (`forbidNonWhitelisted`).
7. Use the shared floating-time helpers (`getUTCHours`) everywhere — no `getHours()`.

## Out of scope

Rule warnings (P3: `OUTSIDE_REGISTERED_WINDOW` etc.), actual hours (P4), manager registering for
staff (B16), dropping `allowCustomAvailabilityTime` in the backend (backlog B20, Ben, after this merges).

## Acceptance (made-up names; NVL Sáng 8–12, Tối 16–21:30)

- Bình opens next week, Mon Sáng → "Một phần" → 10:00 – 12:00 → saved; shows `10-12`; manager's
  Tab Đăng ký shows `10-12` in Bình's row. Choosing 07:00 is not possible (outside khung).
- Bình changes it to whole khung → shows `x`; then "Huỷ đăng ký" → gone.
- After the deadline, Bình's buttons are disabled and an attempt answered `REGISTRATION_CLOSED`
  shows the API message.
- Manager assigns Bình to Mon Sáng from his registration → chip `Bình 10-12`; also assigns Bình to
  Mon Tối → footer for Bình = 2 + 5,5 = **7,5 h**.
- Manager assigns An (registered `x`) to Sun Sáng and sets `10-12` → chip `An 10-12`; clears it →
  chip `An`.
- After publish, Bình's `/my-calendars` shows "Sáng 10:00–12:00".

## Decisions implemented

QĐ-15, QĐ-16, QĐ-38 (manual partial window), D2 (partial windows for availability and assignment), D5.

## Decisions (Huy, 2026-12-04)

- **Q1** Two dropdowns Vào / Ra, 30-minute steps, limited to the khung.
- **Q2** Keep it simple: fixed deadline line + disable after `REGISTRATION_CLOSED`. No backend change.
- **Q3** Partial registration is always available; the `allowCustomAvailabilityTime` setting is
  removed (frontend here, backend B20).

## Open questions for Huy (recommended option first) — original list, kept for history

- **Q1 — How do staff pick a part of a khung?** Two dropdowns Vào / Ra in 30-minute steps limited to
  the khung (**recommended**: no typing errors on a phone, matches `:30` of QĐ-15). Or a text box
  `10-12` like the sheet?
- **Q2 — Showing the deadline to staff.** (a) For now a fixed line "Hạn đăng ký: hết Thứ 7 trước
  tuần làm", buttons disabled once the API says `REGISTRATION_CLOSED` (**recommended**: no backend
  change, both branches use 24 h); (b) Ben first exposes the real deadline to staff (small backend
  item), then Pippo shows the exact date/time.
- **Q3 — Branch setting.** Show "Một phần" only when the branch's `allowCustomAvailabilityTime` is on
  (both are on) (**recommended**, the setting exists in P1-FE's screen); backend enforcement goes to
  backlog B20. Or always show it and drop the setting?

## Depends on

P2b ✅, P2-FE ✅ (merged). Independent of P3.

## API impact

None new (unless Q2 = b).
