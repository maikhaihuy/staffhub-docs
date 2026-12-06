# Roles — how the StaffHub agent team works

StaffHub is built by one human (Huy, owner/decider) and several Claude conversations, each
playing **one role**. Conversations don't share memory and can't talk to each other — they
coordinate **only through files and git**. This repo is the shared board.

| Name (short) | Role | One-line job | Works in | Role file |
|---|---|---|---|---|
| **Blaise** (Blaise) | BA / PO | Analyze the requirement | `staffhub-docs` | [ba-po.md](ba-po.md) |
| **Benedict** (Ben) | Backend dev / Architect | Implement the backend | `staffhub-backend` | [backend-dev.md](backend-dev.md) |
| **Filippo** (Pippo) | Frontend dev / Designer | Build the frontend | `staffhub-frontend` | [frontend-dev.md](frontend-dev.md) |
| **Quintilian** (Quin) | QA / Tester | Review and test everything | the running app | [qa.md](qa.md) |
| **Dominic** (Dom) | DevOps / Release | Ship it safely and keep it running | CI/CD, cloud, `ops/` | [devops.md](devops.md) |

Each runs as its own conversation (Quin with a browser). Huy addresses them by short name; they
refer to each other by short name in briefs, PR text and reports (e.g. "for Ben:", "Pippo: API
changed").

Helpers inside a dev conversation (`spec-reviewer`, `code-reviewer`) are **subagents** defined in
each code repo's `.claude/agents/` — the dev calls them, Huy never talks to them.

Starting a role:
- **Claude Code** (VS Code or terminal, opened in the code repo): type `/ben <task>` in
  staffhub-backend, `/pippo <task>` or `/quin <what to test>` in staffhub-frontend, `/dom <task>` in either. The command
  loads the role files. `.claude/settings.json` gives the session read access to `../staffhub-docs`.
  One session per item — start a fresh one for the next item. Easiest: open
  `staffhub-docs/staffhub.code-workspace` in VS Code — all three repos in one window.
- **Claude app** (Blaise): *"You are Blaise. Read `staffhub-docs/roles/README.md` and
  `roles/ba-po.md`."*

## Flow of one item

```
Huy ⇄ Blaise: clarify (talk only, no files)
  ─▶ agreed → Blaise: requirements/<module>.md + tickets on board.md (short brief only if needed)   [Sẵn sàng]
  ─▶ Ben / Pippo: re-check code → /opsx:propose ─▶ Huy approves the design                         [Đang làm]
  ─▶ Ben / Pippo: /opsx:apply → subagent review → PR                                               [Chờ review]
  ─▶ Quin: tests → qa/<date>-<area>.md, bugs as GitHub issues                                       [QA]
  ─▶ Huy: tests it himself (UAT) and merges                                                        [UAT]
  ─▶ Ben / Pippo: archive the change ─▶ Blaise: ticket → Xong on board.md                           [Xong]
```

Status lives **only** on `staffhub-docs/board.md` (Blaise keeps it current). Requirements by module:
`requirements/`; phases and their UAT criteria: `roadmap.md`.

A feature spanning both repos = backend item first, then frontend item. The backend PR text lists
every API change under **"API changes"**; Blaise turns that into the frontend ticket for Pippo.

## Lifecycle artifacts (AI-native SDLC)

We follow the shape of Anthropic's AI-native SDLC playbook — every stage hands a version-controlled,
agent-readable artifact to the next, and Huy sits at the high-leverage gates — using OpenSpec for
the middle stages instead of a separate spec library.

| Stage | Artifact | Written by | Human gate (Huy) |
|---|---|---|---|
| Plan — intent | `staffhub-docs/requirements/<module>.md` + ticket on `board.md` (+ `briefs/<id>-<slug>.md` when needed) | Blaise | agrees the requirement → ticket `Sẵn sàng` |
| Design — spec | `openspec/changes/<change>/proposal.md` + `specs/` deltas + `design.md` (approach, rejected alternatives, API changes); Pippo adds the screen mockup | Ben / Pippo | approves the proposal |
| Build — plan + diff | `tasks.md`: ordered steps, **tests that must pass**, **rollback** (for migrations) → code | Ben / Pippo | — |
| Test — evidence | test / tsc / lint output in the PR body; QA report `qa/<date>-<area>.md` | Ben / Pippo, Quin | reads blockers |
| Accept — UAT | Huy tests the ticket (DEV, later staging) against the requirement / phase criteria in `roadmap.md` | Huy | **accepts** → ticket `Xong` |
| Review — findings | `openspec/changes/<change>/review.md` (spec-reviewer + code-reviewer findings and what was fixed), summary in the PR | Ben / Pippo | **merges**; extra care for auth/permissions, migrations, payroll |
| Release — deploy | staging on merge to `develop`, production via release PR `develop → main`; `ops/runbook.md` | Dom | approves production deploys |
| Maintain — feedback | `backlog.md` (from QA, Sentry, the sheet parallel run) → new brief | Blaise | prioritises |

`review.md` is archived with the change, so every merged change carries its own audit trail:
what was asked (brief) → what was agreed (spec) → what was built (tasks) → what was checked
(review, QA).

## Who may edit what (one owner per file)

| Path | Owner | Others |
|---|---|---|
| `requirements/`, `roadmap.md`, `board.md`, `backlog.md`, `briefs/`, `plans/`, `README.md`, decisions in `CLAUDE.md` | Blaise | read only |
| `qa/` | Quin (append new reports; never edit old ones) | read only |
| `ops/` | Dom | read only |
| code repos: `.github/workflows/`, `Dockerfile`, `.dockerignore`, `deploy/`, deploy-only build config | Dom | read only |
| `roles/` | Huy (Blaise may propose edits) | read only |
| code repos: everything else (`src/`, `prisma/`, `openspec/`, repo `CLAUDE.md`) | that repo's dev | read only |

If a role needs a change in a file it doesn't own, it **writes a note for the owner** (in its
report or PR text) instead of editing.

## Rules for every role

- **Git**: never commit to `main`/`develop`, never merge — Huy merges on GitHub. Work on
  `feature/…`, `bugfix/…` or `docs/…`.
  - In **Claude Code** (terminal / VS Code — Ben, Pippo, Quin): push your branch and open the PR
    yourself with `gh pr create --base develop` (docs: `--base main`), after Huy's go at the
    "before PR" gate.
  - In the **Claude app** (Blaise, or anyone working through the desktop bridge): pushing is
    blocked — commit with Huy's identity and hand Huy the push command + PR title/body.
  - Exception: Quin may push QA reports (`qa/`) straight to `main` in `staffhub-docs`.
- **Fresh code first**: `git fetch`, check the local branch is current, list unmerged remote
  branches before judging what exists.
- **Decisions are Huy's**: anything ambiguous, irreversible, or out of scope → ask, with a
  recommended default. Record confirmed decisions (Blaise: in `CLAUDE.md`; Ben / Pippo: in `design.md`).
- **Vietnamese** for user-facing copy and for talking to Huy; English for code, specs, these docs.
- Code wins over specs; specs win over this repo.
