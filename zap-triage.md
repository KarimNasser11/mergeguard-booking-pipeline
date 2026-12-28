# ZAP triage

One row per rule decided in baseline.conf. The evidence is what we reproduced ourselves with curl -I or Chrome DevTools, never only the wording of the ZAP report.

Scan: ZAP baseline (passive only). Target: http://localhost:3000, the booking app we run ourselves and are authorized to test.

| Rule ID | Alert | Evidence reproduced | Decision | Reason | Date |
|---|---|---|---|---|---|
| 10021 | X-Content-Type-Options Header Missing (listed under PASS) | `curl -I http://localhost:3000` shows `X-Content-Type-Options: nosniff` | FAIL | Header confirmed present: already fixed in the starter. FAIL makes a regression block the merge | 2026-11-20 |
| 10037 | Server Leaks Information via X-Powered-By | `curl -I http://localhost:3000` shows `X-Powered-By: Express` | WARN | True positive, not fixed yet. Defect BOOK-101 | 2026-11-20 |
| 10038 | Content Security Policy (CSP) Header Not Set | `curl -I http://localhost:3000` shows no `Content-Security-Policy` line | WARN | True positive, not fixed yet. Defect BOOK-102 | 2026-11-20 |
| 10020 | Missing Anti-clickjacking Header | `curl -I http://localhost:3000` shows no `X-Frame-Options` line and no `Content-Security-Policy` with frame-ancestors | WARN | True positive, not fixed yet. Defect BOOK-103 | 2026-11-20 |
| 10027 | Information Disclosure - Suspicious Comments | DevTools > Network > app.js > Response: the only match is `// Select a free slot, then press Book` | IGNORE | False positive: a UI hint with no secret, query, path or internal detail. Recheck if app.js changes | 2026-11-20 |

## Rerun with baseline.conf

- First run (no config): WARN-NEW: 4, IGNORE: 0, FAIL-NEW: 0, exit code 2
- Rerun with `-c baseline.conf`: WARN-NEW: 3, IGNORE: 1, FAIL-NEW: 0, 10021 under PASS, exit code 2
