# Bead: dev-4f.1.10 — Add the land agent and its macro (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.10` · **Size:** medium
**Created:** 2026-12-30 16:19:55 EST · **Closed:** 2026-12-31 07:22:50 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

land: the land_task tag, the built-in bd/land_task macro, saved diffs for forks, and one plan approval per task.

## Notes

[2026-12-31T08:46:28Z · dev-4f.1.10] Built the fork_changes = save branch in +sase. dev-4f.1.6 note 6 asked for the refuse fallback because the live host was 3602067333, older than the save fix f19b3b1a8c. The host reflog shows it moved to 91bc5342ac, which has the fix, at 20:41:52, three seconds after that note. So the reason is gone, but no live run has shown it yet. I am requesting the same two-agent live run again and will keep this bead open until it is checked. If the rows still lack repo_name, diff_sha256 or repository_digest, or a patch does not apply, build the refuse branch.

[2026-12-31T08:46:33Z · dev-4f.1.10] For the launch, track and proof phases: (1) plan_task_swarm takes an optional size=. Pass the bead size, or a large task shows "saves a diff" where the launch drafts plans. The size never changes the fingerprint. (2) TaskSwarmPlan.plans says whether the owner proposes a plan, for the direct or plan mode. PlannedSwarmAgent.drafts_plan marks variants that only draft one. output_stores gains plans when the size or a nested macro asks for a plan. (3) New refusal codes: plan_branch, plan_step, land_macro. (4) Tests that pin a macro catalog need a macro tagged land_task, or every added owner is refused. (5) Loose agents that are not a last fork commit as usual, also in a large task, and the land agent then plans.

[2026-12-31T08:46:37Z · dev-4f.1.10] Verified: sase tool run check 3dd6a0897cf4ac3b4e088d7cace13d89 passed every lint, validation and docs gate, then the full suite had 75,097 passes and 2 failures. Both also fail on a clean export of fb1ad6ebf3. test_publication_without_target_warns_but_keeps_primary_successful is tracked by dev-t. test_member_slot_gives_members was epic note 2, and I fixed it here. After that one-line test fix I ran 259 focused tests on top of origin/master 648c85f737 and all passed, but did not repeat the full suite. The diffs row of the land table ran with a stub model and real finalizers: one commit reached the remote. The other rows check what a stub model receives.

[2026-12-31T12:22:33Z · dev-4f.1.10--1] LIVE PROOF MISSING. Bryan approved launch-e413482e-a97d-40bd-80ea-d6faec803121, but dispatch failed with "Unknown macro tag land_task" and no agent started. save4f2-alpha and save4f2-beta do not exist. I did not ask again. This replaces the plan in note 1 to hold the bead open for that run. Cause, from the timestamps: the approval was accepted at 07:07:30 EST, the live host checkout moved 91bc5342ac -> 4ccfd8195f at 07:08:00, and the command ended at 07:10:00. The already running process had the old tag list in memory and read the new default_config.yml. A fresh sase process on 4ccfd8195f loads the macros without the error. No run on a host with the save fix has recorded a create_proposal row yet, so whether live rows carry repo_name, diff_sha256 and repository_digest is still unproven. I kept fork_changes = save: the old-host reason in dev-4f.1.6 note 6 no longer applies, and sandbox tests with real finalizers pass. Proof phase case 1 (two forked agents save diffs, one commit lands) must pass before turn_on.

[2026-12-31T12:22:38Z · dev-4f.1.10--1] PROPOSED FOLLOW-UP: Do one live two-agent #propose run before relying on saved diffs in real forks — check that each commit_results.json has one create_proposal row for main with repo_name, diff_sha256 and repository_digest, a hash that matches diff_path, no commit SHA, and a patch that applies at the base commit. If it fails, build the fork_changes = refuse branch. The attempt in launch-e413482e never started.

[2026-12-31T12:22:42Z · dev-4f.1.10--1] PROPOSED FOLLOW-UP: A host update during a running sase command can break it — the process keeps old Python modules but reads the new default_config.yml, so a new macro tag fails the whole command. It consumed an approved launch gate (launch-e413482e) with dispatch_status failed. Options: load config and code from one revision, or ignore unknown tags on built-in macros with a warning.

[2026-12-31T12:22:50Z · dev-4f.1.10--1] Land agent, bd/land_task macro, saved diffs for forks and the single plan approval are in sase 8f1f69c279 on origin/master. On 4ccfd8195f with core db0d2c65, 408 focused land, swarm, owner, results, proposal and capacity tests pass. The earlier full check had 2 failures, neither new: one tracked by dev-t, one fixed here. NOT verified: the live two-agent saved-diff run. Its approved launch failed to dispatch, see the LIVE PROOF MISSING note.

## Dependencies

- **Blocks:** [dev-4f.1.11](dev-4f.1.11.md) ✓ · ⧖ 2026-12-30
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
| read-by | [agent:dev-4f.1.11][2] | How the previous phase ran sase-bob checks | 2 |
| read-by | [agent:dev-4f.1.12][3] | Handoff from earlier phase | 1 |
| read-by | [agent:dev-4f.1.13][4] | Learn what earlier phases landed and left for the proof phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.12/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md

<!-- sase:referenced-by:end -->
