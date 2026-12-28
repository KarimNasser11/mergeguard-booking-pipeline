# Local verification before the pipeline was pushed

Every gate was run on this machine before the workflow existed on GitHub, so a red run on the runner would point at the runner and not at the code. Machine: Linux, no Docker, Node.js LTS, k6 v0.54.0 and a portable Chromium through Playwright. Date: 2026-12-28.

| Gate | Command | Result |
|---|---|---|
| API tests | `npx playwright test --project=api` | 6 passed (0 failed). Includes the 401 test, which needs `DEMO_TOKEN` from `.env` |
| UI smoke | `npx playwright test --project=ui` | 2 passed. The home page shows free slots, and a visitor books a slot and the booking is removed afterwards |
| k6 smoke | `BASE_URL=http://localhost:3000 k6 run perf/smoke.js` | 60 requests, 120/120 checks passed, http_req_failed 0.00%, p(95)=5.02 ms against the required p(95)<500, avg 1.55 ms. All three thresholds held, exit code 0 |
| npm audit | `npm audit --audit-level=high` | exit code 0, `found 0 vulnerabilities` |
| ZAP baseline | not run here | no Docker on this machine, so the passive scan runs only in the security-zap job. The decisions in baseline.conf and zap-triage.md are the course's reproduced evidence and are re-checked by the first CI run |

## Notes on the local runs

- The UI project used the installed Chrome build (`channel: 'chrome'`) because the Playwright browser download is not available on this machine. On the runner the workflow installs Chromium itself with `npx playwright install --with-deps chromium`, so nothing in the repository depends on this local choice.
- The k6 numbers above are a local baseline on one machine, not a capacity claim. The gate only asserts the three thresholds on the runner.
- Nothing was pointed at a host we do not own: the app was started from this repository on `localhost:3000`, and every scan and load run used that address.
- `package-lock.json` was generated with `npm install` and is committed, so every run uses `npm ci`.

## What still has to come from CI

The evidence the brief grades is a red pipeline and its green rerun: the pull request link, the failing job log, and the merge button blocked by `quality-gate`. Those cannot be produced locally, so they are filled into `docs/pipeline-evidence.md` and `README.md` from the actual runs.
