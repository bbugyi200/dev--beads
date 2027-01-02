# Bead: dev-66.1.3 — The sase urgency command and the %u menu

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.3` · **Size:** small
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-02 09:08:06 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

cli: add sase urgency list, set and auto, and show each level's description when completing %u.

## Notes

[2027-01-02T14:07:36Z · dev-66.1.3--1] PROPOSED FOLLOW-UP: test_publication_without_target_warns_but_keeps_primary_successful fails in checkouts with long paths — tests/test_commit_workflow_publication_outcomes.py (sase) asserts the unsplit cwd path in Rich console output that wraps mid-path. Reproduced in sase check run 643550dfd3c9de36e44327cc12381d95 (triaged KNOWN witness 1cbb7065f8dd0988e4ff1f6a1fc5cd14; same clean-base failure as dev-66.1.2 Note #1; dev-12 is unrelated sase-core SUN_LEN).

[2027-01-02T14:07:40Z · dev-66.1.3--1] HANDOFF for picker (dev-66.1.7): reuse urgency_profile_moment, urgency_level_limits, urgency_worker_weight, format_urgency_units, preview_urgency_switch, set_urgency_profile, and clear_urgency_profile from sase/core/runner_slots/urgency.py, plus parse_until_timestamp, format_end_summary, and format_hours from sase/main/_urgency_time.py.

[2027-01-02T14:08:06Z · dev-66.1.3--1] Implemented sase urgency CLI (list/set/auto, -u/-p, -j/--json, agent-caller refusal, config problems, waiter counts, switch preview) and %u/%urgency completion menu with descriptions and live profile limits across sase-core and sase, removed both dev-66.1.3 --epic-symbol Justfile entries, and updated/regenerated CLI and reference docs. Verification: sase-core full 'sase tool run check' passed (run b53c45dcce8a5d0e8645d5eab9c333cf, exit 0, 15m 1s); sase full 'sase tool run check' (run 643550dfd3c9de36e44327cc12381d95) passed all 21 fmt/lint/symvision/SASE-validation/docs gates and 76637 tests with 1 failed — the known clean-base long-path Rich-wrapping failure tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful (triaged KNOWN witness 1cbb7065f8dd0988e4ff1f6a1fc5cd14, verdict no_new_failures; recorded in Note #1 citing dev-66.1.2 Note #1).

## Dependencies

- **Depends on:** [dev-66.1.2](dev-66.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.7](dev-66.1.7.md) ◐ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.8](dev-66.1.8.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.3](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.3.md) | [dev-66.1.3](dev-66.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.6][1] | See sibling phase state and notes | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
