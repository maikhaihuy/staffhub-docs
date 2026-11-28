> **Status (re-checked 2026-11-28 against `staffhub-backend` `develop` @ `bf2beaf` and the unmerged spec-02 branch): ⛔ NOT DONE.**
> `AvailabilityService.create()` still has no branch-membership check. Folded into **P2**
> (`weekly-schedule-lifecycle`) in [`plans/2026-11-28-manager-parity-proposals.md`](../plans/2026-11-28-manager-parity-proposals.md),
> but can still ship on its own. Line references below are from 2026-09-08 — re-check before applying.
> Originally written 2026-09-08 (Project doc `claude/spec-04-availability-branch-membership-check.md`).

# `fix-availability-branch-membership-check` — backend spec (v1)

Checked against `staffhub-backend` `develop` @ `bf2beaf`, plus the (not-yet-merged)
`feature/openspec-proposal-expose-manager-availability-view` branch (`576694e`) — this spec is
independent of that branch and can ship before, after, or alongside it; it touches a different
method in the same file (`create()`, which that branch does not modify).

This is gap #5 from the 2026-09-07 backend availability/scheduling gap audit, split out into its
own small change on request — gap #4 (`scheduleGenerationDay` / auto weekly generation) is
intentionally **not** included here; it stays manual for v1, per the original "keep it simple, no
edge cases yet" scope.

## Why

`AvailabilityService.create()` (`src/modules/availability/availability.service.ts`) checks that
the caller is registering for *themselves* (`createAvailabilityDto.employeeId !== employee.id` →
`ForbiddenException`) and that the `SubShift` exists, but never checks that the `SubShift` belongs
to a branch the employee actually works at (`EmployeeBranch`). Today, any employee who knows (or
guesses) a valid `subShiftId` can register availability for a shift at a branch they have no
`EmployeeBranch` row for at all — e.g. an employee at "Chi nhánh Q1" registering for a sub-shift at
"Chi nhánh Q7". Low risk (registering isn't the same as being assigned), but it pollutes the
Manager's availability view with irrelevant rows once `expose-manager-availability-view` ships, and
there's no reason to allow it.

## What Changes

Single file: `src/modules/availability/availability.service.ts`.

1. Change `create()`'s `subShift` lookup to include the parent branch:
   ```ts
   const subShift = await this.prisma.subShift.findUnique({
     where: { id: createAvailabilityDto.subShiftId },
     include: { masterShift: { select: { branchId: true } } },
   });
   if (!subShift) {
     throw new NotFoundException('Sub shift not found');
   }
   ```
2. Right after the not-found check, add the membership check using the branch list the JWT
   strategy already computes per request (`AuthenticatedUserDto.branches` —
   `user.employee?.employeeBranches.map(eb => eb.branchId)`, see
   `src/modules/auth/strategies/jwt-access.strategy.ts`). No new Prisma query needed:
   ```ts
   if (!currentUser.branches.includes(subShift.masterShift.branchId)) {
     throw new ForbiddenException(
       'Employees can only register availability for a branch they work at',
     );
   }
   ```
3. To get `currentUser.branches` into `create()`, change its signature from
   `(createAvailabilityDto, currentUserId: number)` to
   `(createAvailabilityDto, currentUser: AuthenticatedUserDto)` — mirrors how the controller
   already injects the full `AuthenticatedUserDto` via `@AuthenticatedUser()`, just passing it
   through instead of narrowing to `.userId` at the call site. `getCurrentUserEmployee` still takes
   a plain `userId`, so call it as `getCurrentUserEmployee(currentUser.userId)`.
4. `src/modules/availability/availability.controller.ts`: update the `create()` handler to pass
   `currentUser` instead of `currentUser.userId`:
   ```ts
   create(
     @Body() createAvailabilityDto: CreateAvailabilityDto,
     @AuthenticatedUser() currentUser: AuthenticatedUserDto,
   ) {
     return this.availabilityService.create(createAvailabilityDto, currentUser);
   }
   ```
5. Leave `update()`/`remove()`/`findAll()`/`findOne()` untouched — this change is scoped to
   `create()` only.

### Ordering of checks

Keep the existing self-only check first (cheaper, no DB hit), then the not-found check, then the
new branch-membership check — so a request for a nonexistent `subShiftId` still 404s rather than
403ing on a branch check it can't evaluate.

## Non-Goals

- No change to `AvailabilityService.update()` — it already 403s on non-owned rows via a separate
  manual check, and an update never changes `subShiftId`, so there's no branch to re-validate.
- No retroactive cleanup of any `Availability` rows that may already exist for a mismatched branch
  under the old, unchecked behavior — out of scope; a one-off audit query, not a code change.
- No change to `Assignment` creation — a Manager assigning an employee across branches is a
  separate, existing authorization surface (`$managedBranches`-scoped `assignments` grant),
  untouched by this spec.
- Still no `Prisma migration` — `EmployeeBranch` and the JWT's `branches` claim already exist.

## Testing Plan

- Unit (`availability.service.spec.ts`): `create()` throws `ForbiddenException` when
  `subShift.masterShift.branchId` isn't in `currentUser.branches`; succeeds when it is; existing
  self-only and not-found cases still pass with the new `currentUser` param shape.
- E2E: extend (or add to) the availability e2e spec with one case — an Employee at Branch 1 gets
  `403` calling `POST /availability` with a `subShiftId` belonging to Branch 2's `MasterShift`.

## Impact

Changed: `src/modules/availability/availability.service.ts`,
`src/modules/availability/availability.controller.ts`,
`src/modules/availability/availability.service.spec.ts` (+ e2e). No schema/migration, no seed
change, no new dependency.

## Done when

- An Employee can no longer register availability for a `SubShift` outside every branch they have
  an `EmployeeBranch` row for; the existing "self only" and "sub-shift must exist" checks are
  unaffected; all previously-passing `create()` tests still pass with the updated signature.
