# Bead: dev-66.1.4 — The level follows the work

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.4` · **Size:** medium
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-02 06:51:19 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

travel: carry the level through sessions, swarms, restarts, epics and the approval panel, and add -u to sase bead work.

## Notes

[2027-01-02T11:50:51Z · dev-66.1.4] PROPOSED FOLLOW-UP: show urgency levels beside roles in sase role list — the command prints each role weight and capacity but not what a level such as %u:2 would give, so a person choosing -u or %u has to open the config or the approval panel.

[2027-01-02T11:50:56Z · dev-66.1.4] PROPOSED FOLLOW-UP: fix three sase tests that fail without any urgency change — (1) tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check fails on clean base 20ad6bbfd0 with prettier 3.8.1; (2) tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails on clean base 20ad6bbfd0 in a checkout with a long path (also noted by dev-66.1.2); (3) tests/ace/tui/artifact_file_viewer/test_entrypoint.py::test_viewer_entrypoint_holds_pane_failure_until_key_then_notifies_parent fails when a long temp path wraps artifact.pdf across two lines, and passed in 3 of 3 reruns.

[2027-01-02T11:51:01Z · dev-66.1.4] PROPOSED FOLLOW-UP: make the symvision stage say that the linked sase-bob checkout is missing — in a sase checkout opened from another project, sase/repos/linked/sase-bob does not exist, and just _lint-symvision reports nine pragma errors (does not reference symbol ...) before it checks any symbol. Opening sase-bob and setting SYMVISION_EXTERNAL_REPO_PATHS to it makes the stage pass.

[2027-01-02T11:51:07Z · dev-66.1.4] HANDOFF: a level crosses to a new attempt or a standalone coder in SASE_URGENCY (the saved level and its source), and a job agent that is handed one keeps it instead of urgency.job_level. A standing-task run request refuses -u.

[2027-01-02T11:51:19Z · dev-66.1.4] Verified on the tree merged with sase origin/master 20ad6bbfd0 (which includes dev-66.1.5). One %u now reaches later turns, swarms, epics and nested epics, restarts, retries, hijacks and epic recovery; sase bead work takes -u/--urgency for epics, tasks and tales; Custom Approval has an Urgency field. Tests: the full fast suite, run directly with pytest in three parts, gave 76841 passed, 27 skipped, 3 failed. Two failures reproduce on clean base and the third passed 3 of 3 reruns (see the follow-up note). Every lint, docs and validation stage of just check passed when run one by one; symvision needed SYMVISION_EXTERNAL_REPO_PATHS set to an opened sase-bob checkout. All 29 plan gate PNG tests passed. The one sase tool run check (5ebd71c5a4319bdf4151d8966d1de246) ran before the merge and exited 1 on symvision (missing sase-bob checkout), the docs word limit (fixed since) and the known publication test; the wrapped check was not rerun after the merge. sase-core needed no change.

## Dependencies

- **Depends on:** [dev-66.1.2](dev-66.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.8](dev-66.1.8.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.4](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.4/README.md) | [dev-66.1.4](dev-66.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.4][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-66.1.6][2] | See sibling phase state and notes | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
