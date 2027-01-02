# Bead: dev-4y.1.3 — Numbers in Stats, period reports, and briefs

[Bead Pages](../README.md) / [dev-4y.1](dev-4y.1.md) / dev-4y.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.3` · **Size:** medium
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2027-01-01 08:58:44 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

## Description

report: add the ordered `numbers` list to `bob stats show` and `bob periods show`, with coverage, pending, since, typical, and bars, plus human output, briefs, and contract docs.

## Notes

[2027-01-01T13:58:21Z · dev-4y.1.3--3] For the band and turn-on phases: `bob stats show` lists only the numbers whose series are in that report, which is every visible one under -a. In `bob periods show`, `numbers` is absent for future periods and for numbers in stats.hide. Today is never added up, even for a hand-typed value. Yesterday with no daily note counts as a gap, not as pending. A future or untracked bar has quality not_tracked and a null value. typical is null when a closed period has a gap, when tracking began mid-period, or when fewer than 2 earlier periods are complete; on an open period it is set with relation null while no day is blank. `bob periods show <DAY>` has no numbers; the day strip reads them from bob stats show. The brief stays at v3 and gains facts.numbers.

[2027-01-01T13:58:26Z · dev-4y.1.3--3] PROPOSED FOLLOW-UP: Say "not entered" for blank hand-typed numbers — stats points and day briefs still give the generic reason `field "pages_read" is absent`, which reads badly beside "not collected".

[2027-01-01T13:58:44Z · dev-4y.1.3--3] Added the ordered numbers list to bob stats show and bob periods show (coverage, through, pending, since, strict typical, bars), a Numbers group in the human output, a numbers line in day and period briefs, and the contract docs, all in bob-cli. Verified: sase tool run check passed (run 2d70e8d3fd748fef35e4e5bfcbad1493: fmt, clippy, 7358 tests, 0 failed), including 12 new CLI tests in tests/cli/stats_numbers.rs; just docs-gen made no generated changes and just docs-check passed. With no numbers configured, 11 stats, period and brief outputs are byte-identical between the installed bob and the new one. Tests used temporary vaults only.

## Dependencies

- **Depends on:** [dev-4y.1.2](dev-4y.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-4y.1.4](dev-4y.1.4.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-4y.1.5](dev-4y.1.5.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-54.1.5](../dev-54/dev-54.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.3](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.1.3.md) | [dev-4y.1.3](dev-4y.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4y.1.3--3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-4y.1.4][2] | See what the previous phase landed | 2 |
| read-by | [agent:dev-54.1.5--1][3] | Confirm resolution of the prerequisite phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.1.3.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.4/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
