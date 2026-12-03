# installerwindows.fr

French guides to cleanly (re)install and tune Windows 11.

## Verify

- `pnpm run check` (lint, format check, typecheck, tests). Tests need the dev Postgres running (`just prod` and `just down` stop it) with an `installerwindows_test` database, and a `.env.test` copied from `.env.test.example`.

## Release

- `release-it` runs the checks and the build, pushes to main and publishes the GitHub release, which triggers the production deploy (`.github/workflows/CD.yml`).
- Without a terminal: `GITHUB_TOKEN=$(gh auth token) mise exec -- pnpm exec release-it <increment> --ci --github.web=false`, then watch the "CI/CD prod" run.
- CI does not gate the deploy. Gating CD on CI after the release was rejected (a published release whose deploy fails makes no sense): a better fix has to verify before the tag exists.

## UI preferences

- Outlined indicators (gray when inactive, blue border and halo when current, the number inside the circle) and small blue text labels: no filled blue badges or pills, no gradients.
- Redesign for WCAG AA, one area at a time. On an uncertain design choice, offer 2 or 3 options, or a throwaway `?variant=` prototype on the real page.

## Gotchas

- Never export `.env` into a shell (`set -a; . ./.env`) before `node ace` or `pnpm` commands: process variables override `.env.test`, which once wiped the dev database. `tests/bootstrap.ts` refuses a database not ending in `_test`.
