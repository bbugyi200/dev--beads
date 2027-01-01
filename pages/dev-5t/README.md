# Bead: dev-5t — sase: #plan beside a macro that forks tells every variant to propose a plan

[Bead Pages](../README.md) / dev-5t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-5s.opus](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-5s.opus/README.md) · **Size:** medium
**Created:** 2027-01-01 10:08:26 EST

## Description

In a task's `sase` block, `#plan` beside a macro that forks does not move to the agent that returns the task. Each variant is told to propose its own plan, and the owner is not told to plan.

Cause: `_steps` in `src/sase/bead/task_swarm_plan.py` calls `plan_segment_slots(original, sole=False)`. When the `%{ | }` is only visible after a macro expands, the slots come back with every macro expanded, `#plan` included. `take_plan_calls` in `_task_swarm_land.py` then looks for a `#plan` call, finds only its text, and returns no call. So `TaskSwarmPlan.plans` is false and the variants keep the planning instructions.

Expected: the same plan as for the literal fork. The variants draft, the owner proposes, and a person approves once. If that can't be done, refuse the block.

Fix idea: take the planning calls from the step's source before it is fanned out. `test_the_plan_of_a_last_fork_moves_to_the_owner` covers a macro that hides `#plan`. It has no case for a macro that hides the fork.

Found on sase 9821c26973 by calling the planner. No agent was launched, so what happens at approval is inferred from the prompts.

---

\## Bug

- **Location:** `src/sase/bead/task_swarm_plan.py (_steps) and src/sase/bead/_task_swarm_land.py (take_plan_calls)`

With a macro `m_opus_sonnet: "%{%m:opus | %m:sonnet}"`, call `plan_task_swarm(block, bead_id="dev-zz", project=<key>)`:

- `#plan %{%m:opus | %m:sonnet}`: `plans=True`, both variants have `drafts_plan=True`, and the prompt of `land` has `#plan`.
- `#plan #m_opus_sonnet`: `plans=False`, `drafts_plan=False`, `land` has no `#plan`, and both variants' prompts say "submit it with `sase plan propose`".

`sase bob preview` shows the second block as "saves a diff" and "commits, returns the task", with no mention of a plan. `#m_opus_sonnet #plan`, `#grill #plan #m_opus_sonnet` and `#if_so_plan #m_opus_sonnet` also give `plans=False`.


Anyone who writes #plan with a fork macro in a sase block gets one plan request per variant instead of one. Writing the fork out avoids it.

## Lineage

```mermaid
flowchart TD
    n0["dev-5t: sase: #plan beside a macro that forks tells every variant to propose a plan [open]"]
```
