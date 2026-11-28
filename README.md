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
| P0 `fix-shift-generation-timezone` | ✅ backend branch `fix/shift-generation-timezone` (`c6f1b67`), not pushed |
| `expose-manager-availability-view` (spec-02) | code done on branch, unit tests green, waiting for PR/merge |
| P0b spec-01 (employee availability registration) | ⛔ not started — live 403 bug for employees |
| P1–P6 | not started |
