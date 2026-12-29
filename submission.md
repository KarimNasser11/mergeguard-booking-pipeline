# Topic 12 project - MergeGuard Booking Pipeline

A GitHub Actions pipeline that blocks every pull request to `main` unless five quality gates pass for a booking app, with one required check, a planted failure diagnosed and a published test report.

## Links

- Repository (public): https://github.com/KarimNasser11/mergeguard-booking-pipeline
- Workflow: `.github/workflows/continuous-testing.yml`
- Published Playwright report (GitHub Pages, from `main`): https://karimnasser11.github.io/mergeguard-booking-pipeline/
- Planted-failure pull request, red: https://github.com/KarimNasser11/mergeguard-booking-pipeline/pull/1
- Green rerun on the same pull request: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589198747
- Green run on main: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589860983

## What the pipeline does

| Job | What it runs | Why it exists |
|---|---|---|
| `api-tests` | `npx playwright test --project=api` | the REST API returns the expected status codes and data; the 401 test proves the delete endpoint is protected |
| `ui-tests` | `npx playwright test --project=ui` in Chromium | the booking page loads and a visitor can book a slot |
| `perf-smoke` | k6, 2 virtual users for 30 s, three thresholds | the app still answers fast enough and without failures under a light, fixed load |
| `security-zap` | ZAP baseline (passive) with `baseline.conf`, plus an explicit exit-code decision | the responses do not regress on the rules we fixed, and a scan that did not run can never pass |
| `dependency-audit` | `npm audit --audit-level=high`, devDependencies included | no high or critical advisory in `package-lock.json` on the day of the run |
| `quality-gate` | reads the five results, `if: always()` | the single required check: failure, cancelled and skipped all block the merge |
| `publish-report` | deploys the UI Playwright report to Pages, `main` only | a red build can be read without opening the runner log |

## The planted failure

One line in `perf/smoke.js`: `p(95)<500` became `p(95)<1`. Nothing else changed. `perf-smoke` fails with exit code 99 (threshold crossed), `quality-gate` fails because a dependency did not succeed, and the merge stays blocked. The five-question diagnosis, the classification (test defect, not product and not environment) and the fix are in `docs/pipeline-evidence.md`; the run was green again on the same pull request after the threshold was restored.

## Evidence files

- `docs/pipeline-evidence.md` - the five questions, the classification, the fix, and the local reproduction
- `docs/local-verification.md` - every gate run on the authoring machine before the pipeline was pushed
- `zap-triage.md` - one row per ZAP rule decided in `baseline.conf`, with the evidence reproduced by hand
- `dependency-triage.md` - the npm audit finding acted on, with rerun evidence
- `docs/images/merge-blocked.png` - the merge button blocked by `quality-gate`
- `docs/images/branch-protection-main.png` - the branch protection rule on `main`

## Scope and limits

- Every load run and every scan targets the booking app started on the runner itself. No other host was touched.
- A passive ZAP scan sends no attacks; it is a sanity check, not proof of security. A k6 run on a shared runner is not a capacity number.
- Three ZAP warnings are open and tracked as defects BOOK-101, BOOK-102 and BOOK-103 rather than silently ignored.
- The repository is a solo project, so approvals are off in the branch protection rule and `quality-gate` carries the merge decision.
