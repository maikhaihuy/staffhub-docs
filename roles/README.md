# Roles — how the StaffHub agent team works

StaffHub is built by one human (Huy, owner/decider) and several Claude conversations, each
playing **one role**. Conversations don't share memory and can't talk to each other — they
coordinate **only through files and git**. This repo is the shared board.

| Role | Runs as | Works in | Role file |
|---|---|---|---|
| BA/PO | its own conversation | `staffhub-docs` | [ba-po.md](ba-po.md) |
| Backend dev | its own conversation | `staffhub-backend` | [backend-dev.md](backend-dev.md) |
| Frontend dev | its own conversation | `staffhub-frontend` | [frontend-dev.md](frontend-dev.md) |
| QA (UI/UX + functional) | its own conversation, with a browser | the running app | [qa.md](qa.md) |

Helpers inside a dev conversation (`spec-reviewer`, `code-reviewer`) are **subagents** defined in
each code repo's `.claude/agents/` — the dev calls them, Huy never talks to them.

Start a conversation with: *"Read `staffhub-docs/roles/<role>.md` and act as that role."*

## Flow of one item

```
Huy ⇄ BA/PO ─▶ briefs/<id>-<slug>.md            (status: ready)
  ─▶ Dev: re-check code → /opsx:propose ─▶ Huy reviews proposal
  ─▶ Dev: /opsx:apply → subagent review → branch feature/… or bugfix/… → PR text for Huy
  ─▶ QA: tests the branch → qa/<date>-<area>.md ─▶ bugs back to Dev (via BA if scope changes)
  ─▶ Huy merges the PR on GitHub ─▶ Dev: archive (on a branch, PR) ─▶ BA: status → done
```

A feature spanning both repos = backend item first, then frontend item. The backend PR text lists
every API change under **"API changes"**; BA turns that into the frontend brief.

## Who may edit what (one owner per file)

| Path | Owner | Others |
|---|---|---|
| `README.md` status table, `backlog.md`, `briefs/`, `plans/`, decisions in `CLAUDE.md` | BA/PO | read only |
| `qa/` | QA (append new reports; never edit old ones) | read only |
| `roles/` | Huy (BA may propose edits) | read only |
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
  recommended default. Record confirmed decisions (BA: in `CLAUDE.md`; Dev: in `design.md`).
- **Vietnamese** for user-facing copy and for talking to Huy; English for code, specs, these docs.
- Code wins over specs; specs win over this repo.
