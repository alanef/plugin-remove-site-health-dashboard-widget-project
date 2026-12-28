# Tests Passed: 1.2.1

**Date:** 2026-12-28T15:26:00Z
**Commit:** 45e06c2a074bf575466d680d88f24e2ff4ab68d0
**Tracked changes at run time:** 0

| Gate | Result |
|---|---|
| composer install | pass |
| composer validate --strict | pass |
| composer run check | pass |
| version consistency | pass |
| build (composer run build) | pass |
| Plugin Check | not run locally (no plugin-check script); CI runs it on the built zip |
| WordPress version | tests site 7.2; current WordPress release 7.2; Tested up to 7.2 |
| PHPUnit (npm test) | pass |

PHPUnit summaries:

    OK (3 tests, 6 assertions)

Full output: tests.log (not committed).
