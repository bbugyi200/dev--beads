# Bead: dev-54.1.1 — SASE records each day's capacity and queue waits

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.1` · **Size:** medium
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2027-01-01 01:29:26 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

record: save each measured interval once, count queue waits by run and start day, and publish recoverable daily totals to machine_capacity_days.json.

## Notes

[2027-01-01T06:29:00Z · dev-54.1.1] PROPOSED FOLLOW-UP: sase test_publication_without_target_warns_but_keeps_primary_successful fails in any checkout with a long path — the expected path is line-wrapped in the warning. On clean base ca6fea19b4 it fails in a 108-character path and passes in a 26-character one. dev-4s.1.3 noted the same test.

[2027-01-01T06:29:05Z · dev-54.1.1] PROPOSED FOLLOW-UP: corroborate existing beads, all seen in gate run 0037b783d4b22907f784ec27f922e818 — dev-5j (test_standing, also fails on clean base ca6fea19b4), dev-w (test_refresh_warmup_gc, fails on the clean base even when its file runs alone, so not only a flake), dev-2h (test_admission child-once, passed on rerun), dev-10 (symvision fails without sase/repos/linked/sase-bob; stopped gate run fa5f7b90a591a6f7d2d714aad3c8b1d0 before any test).

[2027-01-01T06:29:11Z · dev-54.1.1] PROPOSED FOLLOW-UP: sase test_a_cut_off_command_is_handed_over_once[shutdown] failed once in the full suite and passed on rerun; dev-5d tracks the [power-cut] variant. Cause of the [shutdown] failure not investigated.

[2027-01-01T06:29:18Z · dev-54.1.1] PROPOSED FOLLOW-UP: sase test_owner_switch_preserves_per_owner_drafts (tests/ace/tui/modals/test_new_project_create_flow.py) failed once in the full suite and passed on rerun; triage called it FLAKY and no bead search matched it.

[2027-01-01T06:29:26Z · dev-54.1.1] Recorder, queue-wait index, machine_capacity_days.json writer, docs, schema and tests are done in the sase checkout; the commit goes through /sase_final. Gate run 0037b783d4b22907f784ec27f922e818 (full suite, SYMVISION_EXTERNAL_REPO_PATHS set to a sase-bob checkout): every lint stage passed, 75580 tests passed, 9 failed, so the gate itself is red. One failure was from this phase: the new queue-wait database was missing from the SQLite ownership allowlist; fixed in the test list and docs table, and that test now passes. Of the other 8, 5 also fail on clean base ca6fea19b4 and 3 passed on rerun. The full gate was not rerun after that fix. Instead the change was applied to current master d5ea582a8a, where it applies cleanly and 461 targeted tests and mypy on axe and telemetry pass, including two of the base failures that master has since fixed (TUI import budget, task swarm plan). Recovery was also run read-only against this host's live agent index: 62 days in about 6 s. Not verified: the recorder running inside a live scheduler; that is the rollout phase, dev-54.1.3.

## Dependencies

- **Blocks:** [dev-54.1.3](dev-54.1.3.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.1/README.md) | [dev-54.1.1](dev-54.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-54.1.1][1] | Check for changes and prior notes before closing | 3 |
| read-by | [agent:dev-54.1.4][2] | Check recorder status to compare the days file shape with bob's parser | 1 |
| read-by | [agent:dev-54.1.5--1][3] | Cite the landed recorder and route in the decision record | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.4/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
