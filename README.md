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

## Status (2026-11-29)

| Item | State |
|---|---|
| P0 `fix-shift-generation-timezone` (backend) | ✅ merged into `develop` (`3e95524`) |
| spec-02 `expose-manager-availability-view` (backend) | ✅ merged into `develop` (`d758d12`) |
| P0b spec-01 + spec-03 (frontend) | ✅ merged into `develop` (`d9f9ca3`) |
| `docs/link-staffhub-docs` (both repos) | waiting for PR/merge |
| P1 `add-branch-staffing-requirements` (backend) | ✅ merged into `develop` (`101b1d5`) |
| B14 `scope-manager-writes-to-managed-branches` (backend, security) | ✅ merged into `develop`, archived |
| P1-FE `branch-schedule-settings-ui` (frontend) | ✅ merged into `develop` (`fbbc569`), archived as `2026-11-29-branch-schedule-settings-ui` |
| P2 `weekly-schedule-lifecycle` (backend, Ben) | ✅ brief [`briefs/P2-weekly-schedule-lifecycle.md`](briefs/P2-weekly-schedule-lifecycle.md) ready — Ben to start P2a, then P2b |
| P3–P6 | not started |
