# Bead: dev-2z.1.6 — Prove it on two real tasks, install, and link the research

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.6` · **Size:** small
**Created:** 2026-12-27 22:19:03 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Description

rollout: preview the two acceptance tasks with the landed code, time the lookup, add the public research links to the sase-bob docs and the research index, and propose any reinstall that this machine needs through a gate.

## Notes

[2026-12-29T07:54:45Z · dev-2z.1.6] Rollout verification on landed code (sase 3ac0a510d incl. ca13106c9f, bob 0.10.0+348.g7191b19 incl. f4c545f1a & 07fc93b67, sase-bob f751723):
1. Previews:
   - sase:release-train (sase, public): shows pr_only_mode_go_no_go and nightly_release_agent (linked by note and by reading task, deduplicated to one Linked Tasks row; both inline links also gain report words in Notes), and omits sase_release_train_frozen_commit (written by sase-264.final).
   - sase_bob:live-bob-task-bead-mirroring was completed and archived to done/sase_bob_done.md since the plan was written; previewing sase_bob_done:live-bob-task-bead-mirroring (bob-cli, public) shows bob_sase_block_launch_latency in sase and omits bob_task_live_updates (written by research.bob-cli-16u.final).
   - Cross-project audited read: `sase artifact read -p sase research:202612/nightly_release_agent/nightly_release_agent.md "Verify cross-project report read for rollout phase dev-2z.1.6"` succeeded from a fresh dev workspace without opening sase--research, printing the body and auditing without a link.
2. Timing (3 alternating runs of sase:release-train):
   - linked_tasks.enabled=true: 12.565s, 12.663s, 11.986s (median 12.565s)
   - linked_tasks.enabled=false: 7.377s, 7.605s, 7.415s (median 7.415s)
   - Overhead: +5.150s median.
3. Public research links added:
   - dev--research: indexed 202612/bob_task_report_links/bob_task_report_links.md under bobs-org/sase-bob in 202612/public_repositories.md; added header + Related studies + index back-links to bob_task_report_links.md and index back-link to bob_task_report_links__final.md.
   - sase-bob: added design-background sentence beside Linked tasks in docs/dispatch.md and updated README.md Public background bullet.
4. Install comparison: bob (7191b1995) and sase (3ac0a510d) already include all dev-2z.1 commits; sase-bob (957d0c5) is 5 commits behind origin/main (missing cca57b9 and f751723). Proposing `sase update` via custom gate turn.

## Dependencies

- **Depends on:** [dev-2z.1.3](dev-2z.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [dev-2z.1.5](dev-2z.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.6/README.md) | [dev-2z.1.6](dev-2z.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--research | [`dev--research@46592d5`](https://github.com/bbugyi200/dev--research/commit/46592d530d6f8056966bebc90f6d03b8a395b413) | docs(research): index Bob task report links study under sase-bob with back-links | [dev-2z.1.6](dev-2z.1.6.md) | 2026-12-29 02:56:31 EST |
