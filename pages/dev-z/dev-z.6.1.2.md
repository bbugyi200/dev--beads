# Bead: dev-z.6.1.2 — Require Bob requests v2 across the bridge and its test doubles

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.2` · **Size:** medium
**Created:** 2026-12-21 07:31:51 EST · **Closed:** 2026-12-21 08:23:47 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

requests-v2: Pin every agents requests path in sase-bob to schema 2, migrate successful fixtures and retain explicit rejection coverage for other versions.

## Notes

[2026-12-21T13:23:36Z · dev-z.6.1.2] PROPOSED FOLLOW-UP: source sase-bob venv still omits sase-research-artifacts — three tests fail identically on the clean tree until #research_swarm is installed (already tracked as ready task bead dev-15): test_qualify_exposure_and_recheck_destination_respect_mode_visibility, test_preview_shows_all_modes_without_task_text_or_project_keys, test_research_harvest_grant_proof_and_declined_via_tick. After installing the plugin they pass; sase tool run check was green in this environment with that provider plus a source sase-core_rs build (PyPI 0.46.13 lacks analyze_sase_block / validate_task_dispatch).

[2026-12-21T13:23:47Z · dev-z.6.1.2] Pinned sase-bob agents requests to schema 2 only. CONTRACTS['agents requests'] is (2,); AgentRequest requires sase_block (missing/null is BobContractError, never absent). FakeBob.modern() serves agents_requests_migrated.json and agents_requests_task_migrated.json (v1 identity + absent sase_block). v1 recordings remain rejection coverage. Mixed-state agents_requests_v2.json is for block-state tests. Doctor errors on schema 1; status shows v2. Other verbs stay at 1. Error envelopes stay schema 1. sase tool run check passed (lint + fake-bob tests). Three research_swarm tests need sase-research-artifacts (dev-15); they fail the same way on the clean tree without that plugin.

## Dependencies

- **Depends on:** [dev-z.6.1.1](dev-z.6.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-z.6.1.3](dev-z.6.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.2/README.md) | [dev-z.6.1.2](dev-z.6.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need landed evidence and notes for the round-trip matrix | 1 |
| read-by | [agent:dev-z.6.1.2][2] | Need full description, notes, and DECISIONS | 6 |
| read-by | [agent:dev-z.6.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][4] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
