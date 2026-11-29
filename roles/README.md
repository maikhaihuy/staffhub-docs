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

Each runs as its own conversation (Quin with a browser). Huy addresses them by short name; they
refer to each other by short name in briefs, PR text and reports (e.g. "for Ben:", "Pippo: API
changed").

Helpers inside a dev conversation (`spec-reviewer`, `code-reviewer`) are **subagents** defined in
each code repo's `.claude/agents/` — the dev calls them, Huy never talks to them.

Start a conversation with: *"You are Ben. Read `staffhub-docs/roles/README.md` and `roles/backend-dev.md`."*

## Flow of one item

```
Huy ⇄ Blaise ─▶ briefs/<id>-<slug>.md            (status: ready)
  ─▶ Ben / Pippo: re-check code → /opsx:propose ─▶ Huy reviews proposal
  ─▶ Ben / Pippo: /opsx:apply → subagent review → branch feature/… or bugfix/… → PR text for Huy
  ─▶ Quin: tests the branch → qa/<date>-<area>.md ─▶ bugs back to Ben / Pippo (via Blaise if scope changes)
  ─▶ Huy merges the PR on GitHub ─▶ Ben / Pippo: archive (branch + PR) ─▶ Blaise: status → done
```

A feature spanning both repos = backend item first, then frontend item. The backend PR text lists
every API change under **"API changes"**; Blaise turns that into the frontend brief for Pippo.

## Who may edit what (one owner per file)

| Path | Owner | Others |
|---|---|---|
| `README.md` status table, `backlog.md`, `briefs/`, `plans/`, decisions in `CLAUDE.md` | Blaise | read only |
| `qa/` | Quin (append new reports; never edit old ones) | read only |
| `roles/` | Huy (Blaise may propose edits) | read only |
| code repos: `src/`, `prisma/`, `openspec/`, repo `CLAUDE.md` | that repo's dev | read only |

If a role needs a change in a file it doesn't own, it **writes a note for the owner** (in its
report or PR text) instead of editing.

## Rules for every role

- **Git**: never commit to `main`/`develop`, never merge locally. Work on `feature/…`, `bugfix/…`
  or `docs/…`, commit with Huy's identity, and hand Huy the push command + PR title/body. Pushing
  is blocked inside these sessions; Huy pushes and merges on GitHub.
- **Fresh code first**: `git fetch`, check the local branch is current, list unmerged remote
  branches before judging what exists.
- **Decisions are Huy's**: anything ambiguous, irreversible, or out of scope → ask, with a
  recommended default. Record confirmed decisions (Blaise: in `CLAUDE.md`; Ben / Pippo: in `design.md`).
- **Vietnamese** for user-facing copy and for talking to Huy; English for code, specs, these docs.
- Code wins over specs; specs win over this repo.
