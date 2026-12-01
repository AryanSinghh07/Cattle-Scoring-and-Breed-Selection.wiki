# Testing

Every pull request runs these checks in GitHub Actions ([ci.yml](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/.github/workflows/ci.yml)).

| What | Command (in `web/` unless noted) |
|---|---|
| Lint | `npm run lint` |
| Type check | `npm run typecheck` |
| Reminder schedules | `npm run test:schedules` |
| Notification texts | `npm run test:push` |
| Account clean-up (purge-accounts file listing) | `npm run test:purge` |
| Database rules (all migrations + security self-check in PGlite) | `npm run test:db` |
| Browser tests (Playwright, phone + desktop, fake camera) | `npm run test:e2e` |
| API / ML | `python -m pytest` in `api/` and `ml/` |

## Browser tests (Playwright)
- They run against a **built-in fake backend** that replays real recorded API answers, so they need no secrets and no real data.
- Any console error fails a test.
- On Windows without Chromium: `PW_CHANNEL=msedge npm run test:e2e`.
- To watch them run: `npx playwright test --ui` (after `npm run build:e2e`).

Details: [web/e2e/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/web/e2e/README.md).

## Live-site check
[site-check.yml](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/.github/workflows/site-check.yml) tests the deployed site every 6 hours once the `SITE_URL` repository variable is set. If something breaks, it opens a GitHub issue labelled `site-check`, and it closes the issue again when the site is fixed.
