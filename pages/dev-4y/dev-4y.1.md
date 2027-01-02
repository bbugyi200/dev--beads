# Bead: dev-4y.1 — Daily numbers in Bob notes

[Bead Pages](../README.md) / [dev-4y](README.md) / dev-4y.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.land`
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2027-01-02 03:37:34 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_daily_numbers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md

<!-- sase:links:end -->

## Description

Every finished day's note holds its SASE commits, approved plans, and Bob beads opened and closed as plain whole numbers, collected overnight from a configurable list. Daily and period notes show those numbers in one tinted band, periods add them up, and a number Bob could not collect is shown as missing, never as zero.

## Notes

[2027-01-01T17:55:39Z · dev-4y.1.land] LANDING CHECK (dev-4y.1.land, 2027-01-01). Everything is verified except the first scheduled nightly run with the new step, due 2027-01-02 03:30 EST. The epic stays open until that run is checked.

Verified:
- Read all five child notes and the code in bob-cli 30fb4eb37 and 361b9b817, bob-plugins 7348a778, sase-bob ad79873 and chezmoi 5b1b4278. All four reviewer decisions are honored. No child left a NO COMMIT note.
- athena lists the four numbers in bob stats metrics. December 31 matches both source commands: 87 agent commits, 23 plans, 24 opened, 24 closed. January 1 is pending, not zero.
- 2026-W53, 2026-W52 and 2026-Q4 equal the sum of their days. Q4 has 95 of 95 days for commits and plans, and 16 of 16 since December 16 for beads.
- The deployed band code, run on athena's live reports, gives "Yesterday · Thu 87 commits 23 plans 24 opened 24 closed" for today, and shows nothing when the numbers list is absent.
- bob props shows the four properties as read-only with their source and recount command.
- All three hosts have both bob-cli commits and the band (bob-host-currency, 6 of 6 current).
- Failed sources, two skipped nights, a second run with no changes, an edit made during collection, and "6 of 7 days" are covered by tests. bob-cli CI passed on 3d9c40b61. The bob-plugins unit suite gives 15991 passed and 2 failed; the two failures are the calendar problem below.
- Integration: no later commit in the four repositories conflicts with this epic or duplicates it. dev-54.1 builds on it and is still in progress. No epic-symbol entries exist.

Follow-ups:
- dev-4y.1.1 #1 (stale sase floor): duplicate, +1 on dev-3t.
- dev-4y.1.2 #2 (reference pages at the word cap): duplicate, +1 on dev-b. Both pages were at the cap before this epic.
- dev-4y.1.3 #2 ("not entered"): new task dev-61.
- dev-4y.1.4 #1 (two failing tests): new task dev-5z. Cause: the tests expect a 2026 date without its year, so they fail since January 1. They pass with the clock set to 2026.
- dev-4y.1.4 #2 (Day strip preview at 410px): new task dev-60. Same failures on the commit before the band. Likely cause: apollo's wider fallback font.
- From the plan: SASE plan store freshness is dev-62, the bob-cli decision record is dev-63, and the glossary terms are dev-64. The last two wait for dev-54.1.
- Also seen: sase-bob CI is still red from the older handoff test, +1 on dev-2l.
- No proposal was declined.

[2027-01-02T08:37:34Z · dev-4y.1.land--1] LANDED (dev-4y.1.land, 2027-01-02). Note #1 holds the full check of the phases, decisions, integration and follow-ups (dev-5z, dev-60 to dev-64; +1 on dev-3t, dev-b, dev-2l; none declined). This note adds the last open item, the first scheduled nightly run on athena.
- bob-nightly ran 2027-01-02 08:30:01Z to 08:32:14Z, exit 0, 11 of 11 steps ok. Step 2/11 (daily tallies) wrote one note, 2027-01-01, in vault commit a1f08660ac, and left 2026-12-31 unchanged.
- 2027-01-01 matches both sources, read again after the run: 79 agent commits (portfolio total), 24 plans, 34 beads opened.
- 2026-W53 has 5 of 5 days for each number and equals the sum of its days: commits 496, plans 140, opened 189.
- Beads closed is no longer collected. Bryan removed it on purpose after note #1, in bob-cli-1bu (chezmoi 57792dfa). January 1 correctly has no beads_closed value; earlier notes keep theirs.
- No epic-symbol entries. This repository has no Justfile, so there is no just symvision to run.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.1.land.md) | [dev-4y.1](dev-4y.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@954f498`](https://github.com/bugyi-life/dev--plans/commit/954f498cb4d3a79347f5dcb2ba41406d14b45e41) | docs(plans): mark the daily numbers epic done | [dev-4y.1](dev-4y.1.md) | 2027-01-02 03:38:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4y.1.1][1] | Check epic notes and sibling phases | 1 |
| read-by | [agent:dev-4y.1.2][2] | Epic notes and phase states | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.2/README.md

<!-- sase:referenced-by:end -->
