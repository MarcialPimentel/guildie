# Guildie — notes for AI working sessions

Guildie is a mobile-first browser crafting and trading game (TypeScript + Preact web client, PHP 8 + MySQL server on SiteGround).

## Before building anything

- **`docs/GDD.md` and `docs/systems.md` are the source of truth.** `systems.md` says which system a feature belongs to, what data it owns, and its rules.
- **`docs/GDD.md` is the vision.** Read the sections relevant to the task before proposing or writing code, and check every change against its **design pillars** (GDD §2). If a change conflicts with the GDD, raise it rather than silently diverging, and update the GDD (and its Decision Log) in the same PR when a design decision changes.
- Work is tracked as GitHub milestones (M0–M4) and issues. One PR per issue where practical, with `Closes #N` in the description.
- Marz (the owner) designs and playtests; he does not write code. He reviews PRs, playtests, and does the SiteGround steps by hand, so any manual step must come with clear, click-by-click instructions in `docs/`. Give him honest critique (say when an idea weakens a pillar or the economy), recommend an option, and let him make the final call.
- Workflow: a branch per change → a PR with playtest steps → merge on Marz's "merge #N", or a Studio Head proxy merge that passes every check in `_runs/README.md` in the GameDev folder → merge only that PR.

## Non-negotiable rules

- **The server is authoritative.** The client never decides gold, inventory, craft results, procs, timers, or trades.
- **Every game action runs in one database transaction.** Use PDO prepared statements only; never build SQL from strings.
- **No secrets in the repo.** Real credentials live only in `guildie-private/config.php` on the server.
- **Static game data lives in `/content` as JSON**, shared by server and client.
- **Merging to `main` deploys to marz.gg automatically** (`.github/workflows/deploy.yml`). Merge on Marz's "merge #N", or a Studio Head proxy merge that passes every check in `_runs/README.md` in the GameDev folder; merge only the PR named. Never push to `main` directly.
- **Bump the `VERSION` file** for each release. `tools/package.sh` stamps it (plus the CI run number) into the server and the client footer.
- **Database changes are new numbered files in `server/migrations/`** (never edit an applied one). The server applies them itself after a deploy, so they must be safe to re-run and backward-compatible, and **from 006 on must end with the line `-- END NNN`** (see `server/migrations/README.md`; `tools/check_migrations.py` checks it in CI).
- **Test before opening a PR:** `tools/smoke_test.py` against a local server, `npm run build` in `client/` (type check + build), and the Playwright browser tests in `client/tests/` (`play.spec.ts` plays the classic view, `world.spec.ts` the 3D harbor; CI runs all of them on every PR, on a phone and a desktop screen). Deploy details live in `docs/deploy.md`.
- **Private hosting details** (paths, account names, which secrets exist) are in Marz's private doc "Guildie — Hosting & Session Handoff (private)", never in the repo.

## Commands

```
cd client && npm install                                    # once
GUILDIE_API_TARGET=http://127.0.0.1:8080 npm run dev        # dev server (needs a local PHP API)
npm run build                                               # type check + build (client/)
GUILDIE_URL=http://127.0.0.1:8080/games/guildie/ npx playwright test   # browser tests (client/)
python3 tools/smoke_test.py URL                             # API smoke test against a local server
python3 tools/validate_content.py && python3 tools/check_migrations.py
```

Full local setup: `docs/deploy.md` "Local testing".

## Docs

See `docs/README.md` for every doc, its role and whether it's current or historical. Builds are listed in `CHANGELOG.md`; add an entry with each release PR.

## Layout

```
/client            web client: TypeScript + Preact, built by Vite (src/, tests/)
/server/api        public entry point  -> public_html/games/guildie/api/
/server/app        private game logic  -> guildie-private/app/
/server/config     config template     -> guildie-private/config.php
/server/migrations SQL, applied automatically by the server after a deploy
/server/tools      one-off helpers (upload, use, delete)
/tools             package.sh (builds upload zips), smoke_test.py (API test)
/content           JSON game data
/docs              GDD, setup and deploy guides
```

## Ship and build notes

_Read by the `deploy`, `next-build` and `prod-run` skills, which keep no per-game notes of their own. Keep this section current when the deploy or build process changes._

### Shipping (merge, deploy, live check)

- **Default branch:** `main`. **Merge style:** squash.
- **Tests run on the PR, not on the merge.** The `checks` job in `.github/workflows/deploy.yml` ("Deploy") runs on every PR and takes about 6–8 minutes: PHP syntax, content validator, migration check, API smoke test, web client build, realtime room tests, and the Playwright browser tests. So before merging, make sure the branch is up to date with `main`; if it isn't, merge `main` into it and let the checks run again.
- **Deploy:** the same workflow runs on push to `main` and takes about 2 minutes. `build` checks PHP syntax and content and builds the packages, `deploy` uploads the server code and the web client to marz.gg over FTPS and does its own live check, and `realtime` restarts the living city's rooms (a failure there doesn't stop the game deploy). `checks` shows as skipped, which is normal. Every merge deploys, docs-only ones too. Database migrations apply themselves on the next request.
- **Live check:** `curl -s "https://marz.gg/games/guildie/api/index.php?action=ping"`
  - `data.build` must be `"<contents of VERSION> (build <run number of the Deploy run for the merge>)"`, e.g. `0.20.0 (build 122)`. A docs-only merge keeps the version and only raises the build number. The ping doesn't report a commit.
  - `data.schema` should equal the highest number in `server/migrations/NNN_*.sql` (e.g. `013_order_quality.sql` → 13). Migrations apply on the first request after the upload, so the ping call itself triggers it; retry once if it still shows the old number.
  - `data.tick.seconds_since` should be about 300 or less; if it's well over, mention it (the cron tick may be stalled) but don't fail the ship over it.
  - If the Deploy run warns "Live check blocked by captcha", the upload worked but GitHub couldn't see the site. Do the ping from Marz's PC or a browser.
- **Release PRs bump `VERSION`**; check that it changed. Docs-only PRs don't.
- **Playtest link:** https://marz.gg/games/guildie/ (the footer shows client and server build).

### Planning and building the next build

- **Where the next build comes from:** the earliest open GitHub milestone (M0–M4) with open issues. If none has any, use the roadmap in `docs/GDD.md` §12 and `docs/systems.md` (which system a feature belongs to and what it owns; its milestone plans may not be issues yet), plus open issues with no milestone.
- **Playtest notes** arrive as issues labelled `playtest-feedback` and through the in-game Feedback button. Marz reads those on a private page behind a key (`docs/deploy.md`, "Turn on the feedback page"); the key is never in the repo.
- **Version:** bump `VERSION`: minor (0.19.1 → 0.20.0) for new features, patch (0.19.0 → 0.19.1) for fixes and tuning. The build is named after it ("0.20.0: customers who ask for quality").
- **Branch / PR:** `release/<version>`, one PR for the build, one commit per issue, `Closes #N` for each. PR title `<version>: <short summary>`. A single change outside a build uses a plain prefix (`fix/`, `docs/`, `art/`, `ci/`).
- **Before the PR:** the tests under "Test before opening a PR" above, plus `npm test` in `realtime/` if the rooms changed.
- **Docs in the same PR:** `CHANGELOG.md`, the GDD Decision Log for every decision made, `docs/systems.md` for any system change, the current playtest guide (`docs/playtest-m2.md` for M2) with the new steps, `docs/deploy.md` for any manual step.
- **Watch for:** new database tables or columns need a new `server/migrations/NNN_*.sql`. Manual steps for Marz (SiteGround, config.php) need click-by-click instructions in `docs/`.
