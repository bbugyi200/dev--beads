# Bead: dev-5l — sase: the test environment does not clear SASE\_PLAN, so two finalizer tests fail for an agent that has a plan

[Bead Pages](../README.md) / dev-5l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.1.land.md) · **Size:** small
**Created:** 2027-01-01 02:39:35 EST

## Description

Root cause: the list of agent variables that tests/_conftest_environment.py scrubs (near line 548) has no SASE_PLAN. The commit finalizer and the commit workflow read it (finalizers/commit_memory_guard.py, workflows/commit/plan_hooks.py), copy the real plan into the test's repository, and then fail on the uncommitted path. Fix: add SASE_PLAN to the scrub list.

---

\## Bug

- **Location:** `tests/_conftest_environment.py, the scrub list for ambient agent variables`

On sase 451916d594: SASE_PLAN=<any existing plan file> .venv/bin/python -m pytest tests/test_bead/test_land_task_results.py::test_diffs_end_in_one_commit_of_the_chosen_attempt tests/test_finalizers_proposal.py::test_two_proposals_same_second_and_sidecar. Both fail with 'sase stitch create left uncommitted attributable paths in research: sdd/plans/...'. With SASE_PLAN unset both pass.

Agents that implement an approved plan see two false failures in sase tool run check.

## Lineage

```mermaid
flowchart TD
    n0["dev-5l: sase: the test environment does not clear SASE_PLAN, so two finalizer tests fail for an agent that has a plan [open]"]
```
