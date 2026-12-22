# FounderOS (on GladOS): agent rules

These rules hold for every agent; Claude Code loads them through **CLAUDE.md**.
The project notes and the other house rules are in that file: read it next.

## Non-negotiables
- **Never commit or copy secrets.** Credentials live in `.env.local`
  (gitignored) and are read through `lib/creds.ts`. Of the env files, only
  `.env.example` is tracked.
- **Never push to a remote without the operator's explicit yes.** The GitHub
  repo is public. Commit locally, small checkpoints, often.
- **Honest or absent.** Nothing in the UI may claim a state the system is not
  actually in: no placeholder metrics, fake "connected" states, or demo text
  dressed as real data. An unconfigured integration shows a *Not configured*
  badge and a *Set up* link (`SetupLink` / `setupHrefFor`;
  `tests/setup-links.test.ts` enforces it).
- **Tests before claims.** `npm test` and `npm run typecheck` must pass before
  you say a change works.
