# Bead: dev-4f.1.10 — Add the land agent and its macro (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.10` · **Size:** medium
**Created:** 2026-12-30 16:19:55 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

land: the land_task tag, the built-in bd/land_task macro, saved diffs for forks, and one plan approval per task.

## Notes

[2026-12-31T08:46:28Z · dev-4f.1.10] Built the fork_changes = save branch in +sase. dev-4f.1.6 note 6 asked for the refuse fallback because the live host was 3602067333, older than the save fix f19b3b1a8c. The host reflog shows it moved to 91bc5342ac, which has the fix, at 20:41:52, three seconds after that note. So the reason is gone, but no live run has shown it yet. I am requesting the same two-agent live run again and will keep this bead open until it is checked. If the rows still lack repo_name, diff_sha256 or repository_digest, or a patch does not apply, build the refuse branch.

[2026-12-31T08:46:33Z · dev-4f.1.10] For the launch, track and proof phases: (1) plan_task_swarm takes an optional size=. Pass the bead size, or a large task shows "saves a diff" where the launch drafts plans. The size never changes the fingerprint. (2) TaskSwarmPlan.plans says whether the owner proposes a plan, for the direct or plan mode. PlannedSwarmAgent.drafts_plan marks variants that only draft one. output_stores gains plans when the size or a nested macro asks for a plan. (3) New refusal codes: plan_branch, plan_step, land_macro. (4) Tests that pin a macro catalog need a macro tagged land_task, or every added owner is refused. (5) Loose agents that are not a last fork commit as usual, also in a large task, and the land agent then plans.

[2026-12-31T08:46:37Z · dev-4f.1.10] Verified: sase tool run check 3dd6a0897cf4ac3b4e088d7cace13d89 passed every lint, validation and docs gate, then the full suite had 75,097 passes and 2 failures. Both also fail on a clean export of fb1ad6ebf3. test_publication_without_target_warns_but_keeps_primary_successful is tracked by dev-t. test_member_slot_gives_members was epic note 2, and I fixed it here. After that one-line test fix I ran 259 focused tests on top of origin/master 648c85f737 and all passed, but did not repeat the full suite. The diffs row of the land table ran with a stub model and real finalizers: one commit reached the remote. The other rows check what a stub model receives.

## Dependencies

- **Blocks:** [dev-4f.1.11](dev-4f.1.11.md) ◐ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.7](dev-4f.1.7.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.8](dev-4f.1.8.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.10](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md) | [dev-4f.1.10](dev-4f.1.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.10][1] | Check for changes or new notes before finishing | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md

<!-- sase:referenced-by:end -->
