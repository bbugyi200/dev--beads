# Bead: dev-3m.1.5 — Take over a dead agent's bead at launch

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.5` · **Size:** medium
**Created:** 2026-12-29 10:25:32 EST · **Closed:** 2026-12-29 17:04:42 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

takeover: In sase, check the takeover rule before a bead launch starts and again when the runner claims, under a machine-wide lock for that bead, so exactly one new agent wins and a live one is never replaced. See "Phase takeover" in the epic plan.

## Notes

[2026-12-29T22:04:26Z · dev-3m.1.5] PROPOSED FOLLOW-UP: test_publication_without_target_warns_but_keeps_primary_successful fails in long workspace paths — Rich wraps the printed repository path, so the substring check in tests/test_commit_workflow_publication_outcomes.py misses it. It fails the same way on the clean base tree (98d53ceaa6) at a 95-character checkout path, and passes at a short one.

[2026-12-29T22:04:30Z · dev-3m.1.5] For dev-3m.1.6: call refuse_or_stamp_takeover(project, prompt, env) in sase.agent.bead_takeover before the launch; execute_launch_plan already calls it for every launch. For dev-3m.1.7: call claim_bead_for_running_agent in sase.agent.running_bead_claim; it returns the issue, taken_over_from and a prompt notice, or raises BeadTakeoverRefusedError with text for the user. Swap its two dev-3m.1.7 --epic-symbol rows in the sase Justfile for sase-bob pragmas once sase-bob uses it.

[2026-12-29T22:04:42Z · dev-3m.1.5] Verified: a launch that names another agent's bead is checked before a workspace is taken, and again in the runner's claim under the bead lock with a fresh store. New tests cover two launches at once from two workspaces, a planner waiting for approval, a dead owner, a parked hijack, the two-minute wait, another machine, an automatic restart after a takeover, an open bead with a completion failure, and a store that changes between the checks. The commands the finalizer-failure refusal suggests were tested: the give-up command through the real CLI handler, the recover command through launch planning with a fake spawn. sase tool run check: every lint, validation and docs stage passed; 73552 tests passed and 1 failed, test_publication_without_target_warns_but_keeps_primary_successful, which fails the same way on the clean base tree at an equally long path. After that run one function was tidied; ruff, mypy, symvision and the affected tests passed again. sase-core-revision.txt already contained the rule's commit, so it was not changed.

## Dependencies

- **Depends on:** [dev-3m.1.3](dev-3m.1.3.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [dev-3m.1.4](dev-3m.1.4.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3m.1.6](dev-3m.1.6.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md) | [dev-3m.1.5](dev-3m.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.4][1] | Sibling phase results | 1 |
| read-by | [agent:dev-3m.1.5][2] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-3m.1.6][3] | How the previous phase got its check past the sase-bob symbol references | 2 |
| read-by | [agent:dev-3m.1.7][4] | Check takeover API | 1 |
| read-by | [agent:dev-3m.1.8][5] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
