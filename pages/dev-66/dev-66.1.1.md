# Bead: dev-66.1.1 — The rules in sase-core

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.1` · **Size:** medium
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-01 19:15:04 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

core: parse %u, pick the profile for a moment, work out a level's limit, judge all waiting agents from one table, and preview a profile.

## Notes

[2027-01-02T00:14:55Z · dev-66.1.1--1] PROPOSED FOLLOW-UP: sase-core flake dev-13 seen again — telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting failed once under the full check (gil_wait=100.29ms against a 100ms limit, tool run d9bd855334d56e7094bbdc1dab99de3e), then passed alone and in the next full check. +1 on dev-13, no new bead.

[2027-01-02T00:14:59Z · dev-66.1.1--1] FOR PHASE levels (dev-66.1.2), how to use the core:
- Move the pin and accept %urgency/%u in the same sase commit. tests/test_macro_directive_contract.py fails on a core directive that sase does not know.
- read_urgency_config(block) gives {table, problems}. The table is absent when there is any problem. Pass the table back unchanged in every later request.
- pick_urgency_profile({table, choice, timezone, now}) needs an IANA zone name, and now is a Unix time. Pass {table, profile} as "urgency" in the capacity request.
- resolve_turn_queue_weight takes urgency {table, level, source: typed|job, base_role, holds_others}. base_role is the role before a borrowed one. A source of "urgency" has no capacity number, because the queue check works it out.
- A waiting record needs urgency_level, urgency_capacity and urgency_priority (true where the value came from the level). Save the last limit in the existing keys: queue_capacity or queue_capacity_multiplier from the waiter in the snapshot, queue_capacity_from_role = its urgency_capacity_bounded, and wait_priority = its priority. Those are used when the table is missing.
- decide_claim_growth takes urgency_level, from resolve_turn_queue_weight for the borrowed turn.
- NOT in core yet: agent_scan, the compact list and fleet rows do not carry the new agent_meta and waiting.json keys. Phase levels needs the waiting keys on the scan record, and phase rows needs the rest.
- A role other than worker and default is treated like planner: only U0 or a job level covers it.

[2027-01-02T00:15:04Z · dev-66.1.1--1] All 8 steps are in sase-core: %urgency/%u parsing and launch carry, the urgency config table with every problem reported, the profile for a moment, the saved choice, lookup step 4, one table for all waiters, the level in decide_claim_growth, and the one-at-a-time preview, each with Python bindings. Built for keep_free, inactive_to_midnight=yes, choice_ends=yes, sleeping_frees=eight. The three release-blocking tests pass: every planned limit on athena and apollo plus athena at 16; 5 PM, midnight and 6 AM on ordinary days and both clock-change days; and two waiters starting in priority order whichever checks first. sase tool run check passed in full (0e6859250ad1dae089c70f67bff0ee05). An earlier run failed only on the known flake dev-13. Not run live: sase does not call any of this until phase levels.

## Dependencies

- **Blocks:** [dev-66.1.2](dev-66.1.2.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.1](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.1.md) | [dev-66.1.1](dev-66.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.1--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-66.1.2][2] | See what the core phase landed | 1 |
| read-by | [agent:dev-66.1.6][3] | See sibling phase state and notes | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.1.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.2/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
