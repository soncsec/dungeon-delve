# Status

_Updated 2026-12-07._

## Where things stand

- `main` is at M10 (released), plus the dependency fixes from 2026-12-05:
  - #133 merged: dev-tooling bumps, CI's Playwright image moved to v1.65.1, both CodeQL steps on the same version, and cross-spawn 7.1.2 / minimatch 11.0.10.
  - The owner approved an exception to the two-week age rule for cross-spawn and minimatch.
  - #134 merged: Dependabot's first grouped CodeQL update.
- Open Dependabot alerts: 0.

## In progress

- #136 (secret-room e2e race fix) and #135 (vitest 5.1.1) merged 2026-12-07. CI on `main` is green, including the staging build and the ZAP scan.
- **#137** (Dependabot, typescript-eslint 8.74.0): CI is green; waiting for the owner.

## Notes for the next session

- When Dependabot bumps `@playwright/test`, bump CI's Playwright image tag and digest in `.github/workflows/ci.yml` in the same PR.
- On the shared dev machine under load (around 15 or more), these fail locally from timeouts but pass on CI:
  - the unit tests `reach.test.ts` and `maps.test.ts` (5 s timeout)
  - the e2e fps test
  - WebKit e2e (30 s limit)
  CI is the judge.
- The Claude GitHub App isn't installed on the repo, so PR events don't reach sessions. Check CI with `gh api`.
