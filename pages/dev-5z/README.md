# Bead: dev-5z — bob-plugins: two prose task band tests fail since the year turned to 2027

[Bead Pages](../README.md) / dev-5z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 12:50:17 EST

## Description

Proposed by dev-4y.1.4 (note 1) and reproduced by the dev-4y.1 land agent at 7348a778. Not caused by that epic.

Since January 1, 2027, two tests in `scripts/test-navigation-prose-task-band.cjs` fail on every commit, old ones included. They expect the close badge `Done Dec 14` for a task closed in December 2026. `formatCloseBadge`, which `proseTaskCloseBadgeFor` in `plugins/bob-navigation-hotkeys/src/189c-prose-task-model.js` calls, adds the year when it is not the current year, so the badge now reads `Done Dec 14, 2026`. The plugin is right; the tests read the real clock.

Pin the clock in these tests, or build the fixture date from the current year. Then look for other tests in the suite that assume the current year.

---

\## CI failure

- **Node:** `scripts/test-navigation-prose-task-band.cjs: scope helpers: empty copy, key label, close badges, done/ paths; closed rows wear close badges and Archived, and stay full contrast`

Both fail every time, on six commits from 38186fa9^ to 7348a778. With the clock set to 2026-12-31 the whole file passes (27 of 27).

## Lineage

```mermaid
flowchart TD
    n0["dev-5z: bob-plugins: two prose task band tests fail since the year turned to 2027 [open]"]
```
