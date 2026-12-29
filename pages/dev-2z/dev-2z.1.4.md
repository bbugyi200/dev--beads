# Bead: dev-2z.1.4 — Report rows in Linked Tasks (sase-bob)

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.4` · **Size:** medium
**Created:** 2026-12-27 22:19:03 EST · **Closed:** 2026-12-28 22:55:05 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Description

rows: turn a linked report into one confirmed Linked Tasks row, leave out reports the bead's own agents wrote, count private reports on public beads without naming them, apply the same rules to late links, and add the reading rule to the bead.

## Notes

[2026-12-29T02:32:17Z · dev-2z.1.4] PROPOSED FOLLOW-UP: Already tracked by dev-15 — sase-bob source test setup lacks the research_swarm provider. On clean 957d0c5 and this phase, test_research_mode_intake_draft_and_claim_default_and_linker and test_research_reclaim_recognizes_restored_agent_recipe fail identically at test_draft.py:2235 and :2318. The published provider 0.2.0 also rejects the current recipe.

[2026-12-29T03:55:05Z · dev-2z.1.4] Verified report deduplication and stronger labels, sidecar and reference checks, privacy across public text and copies, current-generation author filtering, late timing and retry, and the separate reading rule. In sase-bob, sase tool run check passed with source SASE, core and the research provider (3,970 passed, 160 skipped, 92.32% coverage). All 8 linked-task e2e tests passed with debug Bob 74e19a01e in temporary vaults. git diff --check passed. No epic symbols remained. The host repo has no Justfile on origin/main.

## Dependencies

- **Depends on:** [dev-2z.1.1](dev-2z.1.1.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [dev-2z.1.2](dev-2z.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [dev-2z.1.5](dev-2z.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.4/README.md) | [dev-2z.1.4](dev-2z.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2z.1.4][1] | Cross-check implementation and verification against the phase and final decisions | 2 |
| read-by | [agent:dev-2z.1.5][2] | Predecessor phase notes needed for the words phase | 1 |
| read-by | [agent:dev-2z.1.6][3] | Check landed commit and notes for rollout verification | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.6.md

<!-- sase:referenced-by:end -->
