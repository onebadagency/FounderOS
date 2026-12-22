# FounderOS (on GladOS): project notes for coding agents

@AGENTS.md

## What this is
A Next.js 14 (app router) + SQLite personal operating system. One database
(`lib/db.ts`, opened via `lib/data.ts`), typed with zod schemas in
`lib/schemas.ts`. Pages under `app/`, shared UI under `components/`, domain
logic and connectors under `lib/`. Tests are vitest (`tests/`), including
`smoke.test.ts` (every page renders) and `smoke-api.test.ts` (every GET route
answers 200).

FounderOS v3 is the GladOS codebase plus two things of its own:
- `founderos/`: the FounderOS v1 Agents board and Social pages (`app/agents`,
  `app/social`) and the UI they need. They read GladOS's database and
  connectors; nothing in `founderos/` has its own data layer.
- `lib/demo/`: the demo company. A fresh clone runs in demo mode (Filming, in
  GladOS's words) and `lib/demo/store.ts` builds `demo-data/` from it on first
  start. Demo rows never go into `data/`.

## Project board
This repo has no `docs/PROJECTS.md` and no `docs/projects/`; code comments cite
specs there that were never committed, so do not search for them. If the operator
starts a board in `docs/PROJECTS.md`:
- Read it at the start of a session. Update it before the session ends when a
  step changes state, a blocker clears or a project starts. Absolute dates only.
- Keep its `## Checklist` section in sync with the tables; the status line shows
  it (tick items when done, `!` prefix = waiting on the operator).
- Multi-step projects have `docs/projects/<name>/TASKS.md`: read that folder and
  brief the operator from it when they pick the project. Shipped projects move to
  `docs/projects/_done/`, never deleted.

## House rules
- **No emojis in UI.** Inline stroke icons only.
- **Every colour is a token** in `app/globals.css`; no raw hex in components.
- Keep the seed structural (`lib/seed.ts` seeds departments only): real data
  (`data/`) starts blank. Demo content belongs in `lib/demo/` and only ever
  reaches `demo-data/`.

## Env
`GLADOS_DEFAULT_MODE` (`demo` unless set to `real`: what a fresh clone opens
on), `GLADOS_DB` (db path), `GLADOS_HOST` (bind address; loopback until a password
exists), `GLADOS_PASSWORD_HASH` + `GLADOS_SESSION_SECRET` (written by Setup →
Security, never hand-set),
`BRAIN_PROVIDER` / `GBRAIN_BIN` / `GBRAIN_STORE` (brain), plus connector keys
listed in `.env.example`.

## Worktrees and pull requests

- New worktrees go inside this repo, in `.claude/worktrees/<name>`, never in a folder beside it.
- When a pull request is merged or closed, remove its worktree in the same step with
  `git worktree remove` (never `--force`). Leave a worktree with uncommitted files alone
  and tell the operator.
- No pull request stays open without an owner.
