# MergeGuard Booking Pipeline

A GitHub Actions pipeline that blocks every pull request to main unless five quality gates pass for the booking app.

## The problem

The booking team ships changes to its booking web app and REST API several times a week. Every check runs by hand today, so a slow endpoint, a missing security header or a vulnerable npm package can reach main unnoticed.

## Pipeline layout

```text
triggers: pull_request, push to main
        |
        +--> api-tests ----------+
        +--> ui-tests -----------+
        +--> perf-smoke ---------+--> quality-gate (required check)
        +--> security-zap -------+    |
        +--> dependency-audit ---+    +--> publish-report (main only)
```

## Decisions made up front

- One job per gate: the five gates run in parallel and a failed gate is visible by name.
- One required check: quality-gate. It always runs and fails unless all five results are success.
- timeout-minutes on every job, so a stuck job cannot run for hours.
- npm ci for every install, so each run uses exactly what package-lock.json lists.
- Actions pinned to a major version tag (for example @v4), never to a branch.
- Workflow permissions: contents: read. A job that needs more gets it at job level only.

## Safety rule

Every scan and load run targets only the booking app started on the GitHub runner, which we own and are authorized to test. k6 and ZAP are never pointed at any other host.

## k6 thresholds (from the requirements)

| Metric | Threshold | Meaning |
|---|---|---|
| http_req_failed | `rate<0.01` | Fewer than 1% of requests fail |
| http_req_duration | `p(95)<500` | 95% of requests finish in under 500 ms |
| checks | `rate>0.99` | More than 99% of checks pass |

The threshold values come from the requirements, not from the result we like. A threshold changes only through a written, evidence-based decision.

## Evidence plan

- A planted-failure pull request that shows the merge blocked by quality-gate.
- docs/pipeline-evidence.md with links and screenshots of each run.
- Artifacts uploaded by each job: Playwright report, k6 summary, ZAP reports, npm audit output.
- The Playwright report published on GitHub Pages from main.

## Quality gates

Scope: each gate records what it measured on the runner. A passive ZAP baseline scan and a k6 smoke run on a shared runner are sanity checks, not proof that the app is secure or fast in production.

| Gate | Job name | What it proves | What it cannot prove |
|---|---|---|---|
| API tests | api-tests | The booking REST API returns the expected status codes and data for the tested requests, on a clean npm ci install | That untested endpoints work, or that the API holds up under real production load |
| UI smoke tests | ui-tests | The main booking page loads and the smoke flow passes in Chromium on the runner | That other browsers, screen sizes or every user flow work |
| k6 smoke | perf-smoke | With 2 virtual users for 30 seconds on the runner, the three thresholds held (from the requirements): failed requests under 1%, p(95) under 500 ms, checks over 99% | How many users the app handles in production, or its speed on production hardware |
| ZAP baseline (passive) | security-zap | The passive scan of the app on the runner completed and no rule set to FAIL in baseline.conf triggered. Exit-code decision: 0 and 2 pass, 1, 3 and any other code fail | That the app is secure: a passive scan sends no attacks and only checks the responses it saw |
| npm audit | dependency-audit | No high or critical advisory in package-lock.json on the day of the run, devDependencies included | Unknown vulnerabilities, bugs in our own code, Docker images or GitHub Actions |
| Quality gate | quality-gate | All five test jobs (api-tests, ui-tests, perf-smoke, security-zap, dependency-audit) finished with result success in this run. It always runs, so a failed, cancelled or skipped gate turns it red, never skipped | Anything the five gates cannot prove: it runs no test of its own and only reads their results |

### ZAP exit-code decision

| Exit code | Meaning | Pipeline decision |
|---|---|---|
| 0 | No WARN and no FAIL alerts | Pass |
| 1 | A rule set to FAIL in baseline.conf triggered | Fail (a regression) |
| 2 | Warnings only | Pass: each warning is triaged in zap-triage.md and tracked as a defect, so known warnings do not block every pull request |
| 3 | Scan error: target unreachable, config not read or reports not written | Fail: a scan that did not run is never a pass |
| Any other | Unexpected | Fail |

### devDependencies decision

npm audit --audit-level=high includes devDependencies. Playwright and the other test tools run on the CI runner next to the secrets and the GITHUB_TOKEN, so they stay in the audit. npm audit fix --force is never used on main.

## Branch protection on main

Rule: a classic branch protection rule for the branch name pattern `main` (Settings > Branches).

| Setting | Value | Why |
|---|---|---|
| Require a pull request before merging | On | Nobody pushes straight to main: every change goes through a pull request, so the pipeline always runs |
| Require status checks to pass before merging | On, required check: `quality-gate` | The merge waits for the one check that reads all five gate results |
| Require branches to be up to date before merging | On | The checks must pass on the branch with the latest main in it, not on an old copy |
| Do not allow bypassing the above settings | On | Administrators, the repository owner included, follow the same rule |
| Require approvals | Off (solo project) | You cannot approve your own pull request. A real team turns approvals on |

The required check name `quality-gate` is the `name:` of the quality-gate job in .github/workflows/continuous-testing.yml. Renaming the job means updating the rule in the same change, or every pull request waits forever with "Expected - Waiting for status to be reported".

![Branch protection rule for main](docs/images/branch-protection-main.png)

## Published test report

The Playwright report of the UI smoke tests, published to GitHub Pages by the publish-report job on every push to main after all five test jobs pass:

https://karimnasser11.github.io/mergeguard-booking-pipeline/

- Published: only the playwright-report-ui artifact of the same run, built from test data.
- Never published: the ZAP reports, the npm audit output, the k6 output or any file with a password, token or other credential. They stay run artifacts with 14-day retention.
- Permissions: pages: write and id-token: write on publish-report only. The workflow level stays contents: read.
- Pull requests never publish: publish-report runs only on a push to main.
- Checked after the first deployment: no password or token appears in the published report. Secret masking covers the step log only, never the files inside a report.

## Run the gates locally

You need Git, Node.js LTS (20.12 or newer) and Docker (Docker Desktop on Windows and macOS, Docker Engine on Linux). Docker and Playwright's browser together run smoothly with 16 GB of RAM and slowly under 8 GB: with less memory, run one tool at a time.

Create a `.env` file in the repository folder. It is git-ignored and never committed:

```text
DEMO_TOKEN=<your dummy value>
```

### Playwright and npm audit

```bash
npm ci
npx playwright install chromium   # Linux: npx playwright install --with-deps chromium
npx playwright test --project=api
npx playwright test --project=ui
npx playwright show-report
npm audit --audit-level=high
```

The same commands work in Windows PowerShell, the macOS Terminal and Linux. Playwright starts the app itself through webServer in playwright.config.ts.

### k6 smoke test through Docker

Start the app first with `npm run start` and keep that terminal open. Then run k6 in a second terminal:

```bash
# Linux
docker run --rm -i --network host -e BASE_URL=http://localhost:3000 grafana/k6 run - < perf/smoke.js
# macOS
docker run --rm -i -e BASE_URL=http://host.docker.internal:3000 grafana/k6 run - < perf/smoke.js
```

```powershell
# Windows PowerShell has no < redirection, so the file is piped in
Get-Content perf/smoke.js | docker run --rm -i -e BASE_URL=http://host.docker.internal:3000 grafana/k6 run -
```

Exit code 0: every threshold held. Exit code 99: a threshold was crossed.

### ZAP baseline scan through Docker

With the app still running, from the repository folder:

```bash
# Linux (if ZAP exits with 3 and writes no report, run chmod a+w . first)
docker run --rm --network host -v "$(pwd)":/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:3000 -c baseline.conf -r zap-report.html -J zap-report.json
# macOS
docker run --rm -v "$(pwd)":/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://host.docker.internal:3000 -c baseline.conf -r zap-report.html -J zap-report.json
```

```powershell
# Windows PowerShell
docker run --rm -v "${PWD}:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://host.docker.internal:3000 -c baseline.conf -r zap-report.html -J zap-report.json
```

Read the exit code with the table in ZAP exit-code decision. zap-report.html and zap-report.json are local results: delete them after reading and never commit them.

## Evidence

Every link is a run of this repository. The five-question diagnosis of the planted failure is in docs/pipeline-evidence.md.

- Planted-failure pull request (k6 threshold, merge blocked): https://github.com/KarimNasser11/mergeguard-booking-pipeline/pull/1
- Green rerun on that pull request after the fix: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589198747
- Green run on main after the merge: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589860983
- Published Playwright report: https://karimnasser11.github.io/mergeguard-booking-pipeline/

![Merge button blocked by quality-gate on the planted-failure pull request](docs/images/merge-blocked.png)

## Limitations

- A single local app on the runner: no staging or production target.
- A passive ZAP scan is not proof of security, and a runner measurement is not capacity.
- Pull requests from forks receive no secrets, so the 401 test is skipped there.
- Open ZAP warnings are tracked defects (BOOK-101, BOOK-102, BOOK-103).
- The access-control and input-validation specs of Topic 12 are not part of this gate.

## Results

Every gate was run locally before the pipeline was pushed (`docs/local-verification.md`), so the first CI run tests the workflow and not the code:

| Gate | Local result, 2026-12-28 |
|---|---|
| api-tests | 6 passed |
| ui-tests | 2 passed |
| perf-smoke | 60 requests, 120/120 checks, failed 0.00%, p(95)=5.02 ms against p(95)<500, exit code 0 |
| dependency-audit | `npm audit --audit-level=high` exit code 0, 0 vulnerabilities |
| security-zap | not run locally (no Docker on the authoring machine); first CI run is its first execution |

Pipeline evidence:

- First green run on main: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589860983
- Planted-failure pull request, red: https://github.com/KarimNasser11/mergeguard-booking-pipeline/pull/1
- Green rerun after restoring the threshold: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589198747
- The merge button on that pull request stayed blocked by `quality-gate` while the run was red (`docs/images/merge-blocked.png`).
