# Bead: dev-54.1.5 — Percent tallies and a detail line in bob

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.5` · **Size:** medium
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2027-01-01 13:53:49 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

tally: build on dev-4y.1.2 and dev-4y.1.3 to collect percent tallies with details, average the percents in reports and briefs, and supply both strips with values and fills. Check old readers, update docs, and make the approved glossary and decision changes.

## Notes

[2027-01-01T10:18:10Z · dev-54.1.5] Waiting on dev-4y.1.3 (added as a dependency): the plan needs its reports landed first and it has no code yet. Its agent dev-4y.1.3--esc asked Bryan at 02:53 EST whether it may delete three folders, because apollo was about 4 GiB short of the 20 GiB needed to clone bob-cli. At 05:17 EST apollo had 30 GiB free, so that shortage looks gone, but the question still needs an answer before the phase resumes. No bob-cli code was written for dev-54.1.5 in this turn.

[2027-01-01T18:53:29Z · dev-54.1.5--1] For turn_on, old-reader check of contract D (real pre-percent build of bob-cli 5f7ead601, plus installed ac3f165 for the collector, temporary vault): reports skip capacity with one invalid_number warning and are otherwise identical, so the four counts stay. bob stats collect exits 2 and writes nothing at all ("needs both `from` and `value`"), so athena must have the new bob before the config lands. An unknown sleeps key is ignored. With the new bob the same config fills all three and raises no warning.

[2027-01-01T18:53:34Z · dev-54.1.5--1] For gauge: copy tests/fixtures/tallies/{stats-days,period-open,period-gap,period-complete}.json from bob-cli. kind is "percent" or absent (absent means a count); gauge is null without a value and absent on counts. Period value is the displayed whole percent; Stats value is basis points. Day points of a percent tally now carry typical too, compared in points. Bars and multi-day Stats buckets have a gauge but no detail. A missing wait is value null with "–"; a zero or blank divisor drops the quotient. In human text the detail metrics are named after their IDs (Agents queued, Queue minutes).

[2027-01-01T18:53:39Z · dev-54.1.5--1] Wording that changed, for anything that matches on it: the nightly step is now "daily tallies" and the collect commit subject is "stats: collect daily tallies (N notes)". JSON labels were left alone, so facts.numbers.label in a brief still says Numbers. docs/stats.md#daily-tallies and docs/periods.md#daily-tallies-in-a-period replace the daily-numbers anchors; the old anchors still resolve. If one of the three capacity values is blank in a note, a fill rewrites all three.

[2027-01-01T18:53:44Z · dev-54.1.5--1] PROPOSED FOLLOW-UP: corroborates dev-54.1.4 note 4 — flaky bob-cli test completion::vault::deadline_override_keeps_working failed once in the full check under load (deadline abc:) and passed on rerun; untouched by this phase.

[2027-01-01T18:53:49Z · dev-54.1.5--1] Percent tallies with details in bob-cli: config (percent, minutes, detail, per), collection as one group, contract E in bob stats show and bob periods show, human output, briefs, read-only ownership, docs, fixtures, the daily-tally glossary term and the capacity-days decision record. Verified: full check run 440b1d442a411e13c423c897e1aa1863 passed fmt, clippy and every target except one known load flake in the cli target (6338 passed, 1 failed); rerunning that target on the same code passed 6339/0. just docs-check passes. 13 count-only JSON outputs are byte-identical to a build from before the change. Contract D was run against the real pre-percent build. Temporary vaults only; not tried on the real vault or against live gateways. The commit lands through this turn's /sase_final.

## Dependencies

- **Depends on:** [dev-4y.1.3](../dev-4y/dev-4y.1.3.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [dev-54.1.4](dev-54.1.4.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-54.1.6](dev-54.1.6.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.5](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md) | [dev-54.1.5](dev-54.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-54.1.5--1][1] | Confirm the phase is closed | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
