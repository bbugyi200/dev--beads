# Bead: dev-54.1.4 — bob agents capacity --day reports one day

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.4` · **Size:** small
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2026-12-31 20:10:09 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

fleet_day: add `bob agents capacity -d DAY` to bob-cli, which asks every machine for one day and returns the fleet's percent, queued agents, and queue minutes. Validate each day's coverage and support `sleeps` on a machine row.

## Notes

[2027-01-01T01:09:57Z · dev-54.1.4] PROPOSED FOLLOW-UP: flaky bob-cli test capture_clip::pins::tests::concurrent_saves_all_land_whole — under load (~20) a thread panics at src/native/capture_clip/pins/tests.rs:464 with Busy("saved clips are busy"); failed 1 of 5 full lib runs, no open task bead found, untouched by dev-54.1.4

[2027-01-01T01:10:03Z · dev-54.1.4] PROPOSED FOLLOW-UP: flaky bob-cli test task_agent_ids::tests::only_changed_agent_notes_are_opened_again — "warm" pass reopened all three notes once in a full lib run (tests.rs:218); passed 6 reruns alone, no open task bead found, untouched by dev-54.1.4

[2027-01-01T01:10:09Z · dev-54.1.4] Added bob agents capacity -d DAY and agents.machines[].sleeps in bob-cli. Verified: capacity lib tests and 10 CLI tests with fake curl pass; smoke run shows fleet line plus one per machine; just docs-check passes. sase tool run check: fmt, clippy and every non-lib target passed, but never green in one run — its lib target failed twice; the fixed fixture assertion aside, the only lib failures seen were two unrelated load flakes (see follow-ups), and lib reruns passed 11855/0. Not tested against a real gateway (recorder and route phases still open). For tally/gauge phases: percent, fill and step rules are src/native/agents/capacity/gauge.rs; the client color fixture is tests/fixtures/capacity/percent-gauge.json. docs/reference/configuration.md (5998) and json-outputs.md (6000) are at the 6000-word docs budget, so new text there needs equal trimming.

[2027-01-01T06:48:12Z · dev-54.1.4] PROPOSED FOLLOW-UP: bob-cli flaky test completion::vault::deadline_override_keeps_working (task type flake, size small) — BOB_COMPLETE_DEADLINE_MS=0 is filtered out by deadline_ms() in src/native/completion/mod.rs, so that iteration of tests/cli/completion/vault.rs runs under the 150 ms default and returns no values on a loaded host. Seen on 2027-01-01 on apollo: one full 'sase tool run check' had 6251 passed, 1 failed (this test, message 'deadline 0:'); the rerun on the same tree passed 6252/6252. No duplicate found among task beads.

## Dependencies

- **Blocks:** [dev-54.1.5](dev-54.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.4](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.4/README.md) | [dev-54.1.4](dev-54.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-54.1.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-54.1.5--1][2] | Need contract notes from prior phases | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
