# staffhub-docs

Project-level documents for StaffHub. Code lives in `staffhub-backend` and `staffhub-frontend`;
read [`CLAUDE.md`](CLAUDE.md) first for how the pieces fit together.

## Index

| Path | What |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Project context, repos, decisions D1–D4, cross-repo conventions |
| [`plans/2026-11-28-manager-sheet-parity.md`](plans/2026-11-28-manager-sheet-parity.md) | Replace the Google Sheets for the Manager role: domain mapping, milestones M0–M5, migration + parallel run |
| [`plans/2026-11-28-manager-parity-proposals.md`](plans/2026-11-28-manager-parity-proposals.md) | Proposal briefs P0–P6 in build order — inputs for `/opsx:propose` |
| [`proposals/`](proposals/) | Full specs not yet turned into an OpenSpec change (spec-01, spec-04) |
| [`backlog.md`](backlog.md) | Open items outside the current plan |
| [`archive/`](archive/) | Index of older (Aug–Sep 2026) docs with their final status |

## Status (2026-11-28)

| Item | State |
|---|---|
| P0 `fix-shift-generation-timezone` (backend) | ✅ archived on `fix/shift-generation-timezone`, waiting for PR/merge |
| spec-02 `expose-manager-availability-view` (backend) | code done on branch, unit tests green, waiting for PR/merge |
| P0b spec-01 + spec-03 (frontend `feature/expose-manager-availability-view`) | code done on branch, `tsc` clean, merge after backend spec-02 is deployed |
| `docs/link-staffhub-docs` (both repos) | waiting for PR/merge |
| P1 `add-branch-staffing-requirements` (backend) | ✅ implemented + verified on DB (unit, e2e, migration diff, seed) — ready for PR/archive |
| B14 `scope-manager-writes-to-managed-branches` (backend, security) | ✅ merged into `develop`, archived |
| P1-FE `branch-schedule-settings-ui` (frontend) | 🛠 implemented on `feature/branch-schedule-settings-ui` (`2be1ffb`), tsc/lint clean, manual check pending |
| P2–P6 | not started |
