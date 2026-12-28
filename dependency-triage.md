# Dependency triage

One row per npm audit finding we act on. A row is closed only with rerun evidence: the npm audit lines and the test result after the change, plus the CI run link.

## Gate

`npm audit --audit-level=high` in the dependency-audit job. High and critical findings fail the gate. Moderate and low findings are printed but do not fail it; we record them here when we decide to track them.

## Baseline

- Branch: feat/dependency-audit, after `npm ci`
- `npm audit --audit-level=high`: exit code 0, no high or critical finding

## Findings

| Finding | Advisory | Dependency path | Fix | Decision | Rerun evidence |
|---|---|---|---|---|---|
| lodash 4.17.20, severity high. Practice case on the throwaway branch try/audit-lodash | GHSA-35jh-r3h4-6jhm, Command Injection in lodash: https://github.com/advisories/GHSA-35jh-r3h4-6jhm | Direct dependency (`npm ls lodash`): node_modules/lodash | `npm install lodash@4`: newest 4.x, same major version, no `--force` | Fixed on the practice branch, then the whole change discarded with `git restore`: the booking app does not use lodash, so main never contains it | Before: `npm audit --audit-level=high` exit code 1. After: exit code 0, GHSA-35jh-r3h4-6jhm no longer listed, `npx playwright test` passed |

## CI evidence

- Artifact: npm-audit-output, uploaded by the dependency-audit job
