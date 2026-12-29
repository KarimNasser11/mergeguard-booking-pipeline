# Pipeline evidence

## Planted failure: k6 threshold in perf-smoke

- Pull request: https://github.com/YOUR-USERNAME/YOUR-REPOSITORY/pull/PR-NUMBER
- Red run: https://github.com/YOUR-USERNAME/YOUR-REPOSITORY/actions/runs/RUN-ID

### 1. Which step stopped?

Job perf-smoke, step "Run the k6 smoke test". Every step before it passed, the readiness wait included, so the app was up. quality-gate failed only because perf-smoke finished with result 'failure'.

### 2. What does the full error say?

```text
✗ 'p(95)<1' p(95)=1.36ms
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
Error: Process completed with exit code 99.
```

Exit code 99 is the code k6 returns when a threshold is crossed. Any code other than 0 fails the step.

### 3. What changed since the last green run?

Files changed: one line in perf/smoke.js. `http_req_duration: ['p(95)<500']` became `http_req_duration: ['p(95)<1']`. No change to the app, the workflow or package-lock.json.

### 4. What is the pattern?

Earlier green runs: perf-smoke passed with p(95)<500. This run: every request took more than 1 ms (min=1.38ms in the summary), so p(95)<1 can never pass. Deterministic, not random: a rerun of the same code fails the same way.

### 5. What do the trace and log show?

k6 has no trace, so the job log is the evidence. Measured p(95)=1.36ms. Required: p(95)<500. The app is far inside the requirement, and the other thresholds passed.

## Classification: test defect

- Evidence: the only change is the threshold in perf/smoke.js (question 3), and it departs from the requirement p(95)<500 in the README.
- Not a product defect: the app answered with p(95)=1.36ms, far under 500 ms (question 5).
- Not an environment problem: the readiness wait passed and the failure repeats with the same code (questions 1 and 4).
- Fix: restore p(95)<500. A threshold changes only through a written, evidence-based decision.

## Fix

The threshold is restored, nothing else changed.

```diff
-    http_req_duration: ['p(95)<1'],
+    http_req_duration: ['p(95)<500'],
```

- Green rerun on the same pull request: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589198747 - perf-smoke success, quality-gate success, all five jobs success.
- Green run on main after the merge: https://github.com/KarimNasser11/mergeguard-booking-pipeline/actions/runs/52589860983 - the same five jobs plus publish-report.
- Why the test, not the app: the app answered at p(95) well under 500 ms in the red run itself (question 5), so the app was inside the requirement and only the threshold was outside it.
- Why not "raise the limit until it passes": the threshold comes from the requirement. Changing it needs a written, evidence-based decision, which is the opposite of what this pull request did.

## Reproduced before the pull request

The same script was run locally first, against the app on this machine, to prove the planted threshold fails everywhere and not only on the runner:

```text
k6 v0.54.0, BASE_URL=http://localhost:3000, 2 VUs, 30 s
http_req_duration: avg=1.55ms med=1.34ms p(90)=1.92ms p(95)=5.02ms max=7.83ms
http_req_failed: 0.00%   checks: 100.00% (120/120)
thresholds: all three passed with p(95)<500
```

With `p(95)<1` the same run fails: every request took more than 1 ms, so the threshold can never hold on any machine. That is the difference between a test defect and a slow product.
