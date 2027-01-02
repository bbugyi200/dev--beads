# Bead: dev-4y.1.4 — The numbers band in Obsidian

[Bead Pages](../README.md) / [dev-4y.1](dev-4y.1.md) / dev-4y.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.4` · **Size:** medium
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2027-01-01 11:43:09 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

## Description

band: paint the tinted numbers band under the six facts on daily and period strips, and the Yesterday line on today's note, in bob-ledger-tools, with previews, tests, docs, and a plugin sync.

## Notes

[2027-01-01T16:42:52Z · dev-4y.1.4] PROPOSED FOLLOW-UP: Two bob-plugins unit tests fail on clean master 3ca3b662 — scripts/test-navigation-prose-task-band.cjs: "closed rows wear close badges and Archived, and stay full contrast" and "scope helpers: empty copy, key label, close badges, done/ paths". Both reproduce identically without this phase.

[2027-01-01T16:42:58Z · dev-4y.1.4] PROPOSED FOLLOW-UP: The Day strip preview fails at 410px on clean master — scripts/preview-day-strip.cjs wants at least 3 roots in the screenshot-day legend and gets 2 (apollo, Chromium 1248); likely a font-width difference. Reproduces without this phase.

[2027-01-01T16:43:03Z · dev-4y.1.4] For the turn-on phase: the band is deployed to the vault from apollo, without -F. Until the other hosts have this plugin build and a bob with commit 361b9b817, their strips look as before. A marker for bob-host-currency is the string numbersBandDayModel in main.js. The installed bob on apollo (ac3f165) predates 361b9b817 and sends no numbers list.

[2027-01-01T16:43:09Z · dev-4y.1.4] Added the daily numbers band under the six facts on Day and period strips, and the Yesterday line on today's note, in bob-ledger-tools, with docs/numbers-band.md. Built against real bob JSON from a build that contains 361b9b817, using a temporary vault. Verified: 21 new tests cover the state table on both strips; unit suite passes except 2 prose-task-band tests that fail identically on clean master; build, validate and docs:check pass; perf suite passes except one editor CPU test that failed under machine load and passed on a rerun. Previews reviewed in light and dark, wide and narrow: the period preview passes, and the Day preview's only failures (410px screenshot-day legend) also occur on clean master. Existing height budgets unchanged. Deployed with bob plugins sync, without -F; vault files match the build.

## Dependencies

- **Depends on:** [dev-4y.1.3](dev-4y.1.3.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-4y.1.5](dev-4y.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.4](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.4/README.md) | [dev-4y.1.4](dev-4y.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4y.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-54.1.6][2] | This phase builds on its band | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.6/README.md

<!-- sase:referenced-by:end -->
