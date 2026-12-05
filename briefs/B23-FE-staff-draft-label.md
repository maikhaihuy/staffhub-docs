# B23 Staff see their draft shifts, greyed "Nháp", and locked registrations

Status: ready (Q1 = a, backend #76 merged `8a80e0c`) — Pippo can start
Repo(s): frontend
Owner: Pippo · Builds on backend #73 `staff-draft-visibility-and-registration-lock` (B20 + B22, merged and
archived `fde90cd`) and P2b-FE `partial-availability-windows` (merged, archive pending).
Source: decision D8 in `CLAUDE.md`; backlog B22, B23.

## Why

D8 (2026-12-05): staff see their own shifts as soon as the manager assigns them, draft days included,
so they know early — but a draft can still change, so it must look provisional. Once a registration is
assigned, staff can no longer change or withdraw it themselves. Since #73 merged, the API already
returns draft assignments to staff and refuses edits of assigned registrations; the UI still shows a
draft shift exactly like a confirmed one.

## API (from PR #73 "API changes", backend `origin/develop` @ `fde90cd`)

- Employee `GET /assignments` (own) now includes **draft** days (no `publishedAt` filter). Re-seed needed.
- `/availability` responses: `status` is no longer masked — a draft-assigned registration is `ASSIGNED`.
  Each row carries `subShift.masterShift.publishedAt` (null = Nháp).
- `PATCH` / `DELETE /availability/:id` on the caller's own registration → `409`,
  `details.code: "ALREADY_ASSIGNED"`, message "Bạn đã được xếp ca này, liên hệ quản lý để đổi", whenever the
  employee has an assignment on that khung (draft or published).
- `PATCH /availability/:id` accepts `startTime: null, endTime: null` → back to whole khung (one null + one
  value → 400).
- Removing an assignment puts its registration back to `REGISTERED`.
- **BREAKING**: `allowCustomAvailabilityTime` dropped from branch schedule config (frontend already
  stopped sending it, #51).
- **#76** (merged `8a80e0c`): assignment responses now include `subShift.masterShift.publishedAt` (Q1 = a).

## Scope

1. **`/my-calendars`**: a shift with `assignment.subShift.masterShift.publishedAt === null` is shown greyed
   with the label "Nháp – có thể thay đổi"; published ones unchanged. Add `publishedAt: string | null` to
   the frontend assignment type (`features/assignment/types`) for `subShift.masterShift`.
2. **"Đăng ký ca"** (`/my-availabilities/…`): an `ASSIGNED` registration shows "Đã được xếp ca"
   (plus "Nháp" greyed when `publishedAt` is null) and **no** Thay đổi / Huỷ đăng ký buttons; a
   `409 ALREADY_ASSIGNED` from a stale screen shows the API message and refreshes.
3. **Back to whole khung** uses `PATCH` with both times `null` instead of today's DELETE + POST
   workaround (`registration-sheet.tsx`), so the registration keeps its id.
4. Vietnamese copy; 390 px.

## Out of scope

Seeing colleagues' shifts (B24, needs B17); manager screens (unchanged); notifications.

## Release

#73 is already on `develop`. Ship B23 **together with or right after** #73 on every environment
(staging/prod via Dom, DB re-seeded): between the two, staff see draft shifts without the "Nháp" label.
Until B23 merges, keep the DEV DB in mind when testing staff screens.

## Acceptance (made-up names)

- Manager assigns An to Mon Sáng of the unpublished week 14/12 → An's `/my-calendars` shows Mon Sáng greyed
  "Nháp – có thể thay đổi"; after Chốt lịch it shows normally.
- An's "Đăng ký ca" Mon Sáng shows "Đã được xếp ca" + "Nháp", no Thay đổi / Huỷ đăng ký.
- An keeps an old tab open and taps Huỷ đăng ký → toast "Bạn đã được xếp ca này, liên hệ quản lý để đổi",
  the screen refreshes, the registration is still there.
- Manager removes An → An's registration shows "Đã đăng ký, chờ xếp ca" with Thay đổi / Huỷ đăng ký again.
- Bình (not assigned) changes Mon Tối from `18-21:30` to Cả khung → one `PATCH` with `null` times; the
  registration id is unchanged.

## Decisions implemented

D6, D8; QĐ-26 (staff schedule view), backlog B22/B23.

## Decision (Huy, 2026-12-05)

- **Q1** (a): backend adds `publishedAt` to assignment responses — done in #76.

## Open question (history)

- **Q1 — How does `/my-calendars` know a shift is a draft?** (a) Ben adds `publishedAt` to the
  `masterShift` select of assignment responses — one line + test, no breaking change; Pippo then reads
  it (**recommended**; small backend PR before or with B23). (b) Pippo fetches `/master-shifts` for the
  week and joins by id (more requests, extra code, no backend change).

## Depends on

#73 ✅, #76 ✅ (both merged; re-seed the DEV DB), P2b-FE ✅ (merged).

## API impact

None new beyond #73 and #76.
