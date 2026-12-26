# Bead: dev-2b — sase: Bob recipes silently drop agents from undeclared swarms and ignore %if:: and %proc

[Bead Pages](../README.md) / dev-2b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-2a](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2a/README.md) · **Size:** medium
**Created:** 2026-12-26 14:01:11 EST

## Description

A Bob task's `sase` block can pass every check and then run something different from what it says. Nothing warns the author. Found while reading and probing the code for another question (planning and compile checks only, no live launch).

**Case 1: a swarm macro that does not declare `task_dispatch`.** Bob accepts it as a single agent, and inline expansion keeps only the text before the first `---`. The other agents never exist.

- `compile_sase_block_task_prompt` returns no swarm plan and no diagnostic, so the block is treated as one worker.
- `sase/src/sase/macro/_processor_render.py:159` then renders `segments[0]`.
- The check meant to catch this, `missing_task_dispatch` in sase-core `editor/sase_block/analyze.rs:617`, only looks for a `swarm` tag. `MacroTag` in `sase/src/sase/macro/tags.py` has no `swarm` member, so an author cannot set it.
- The shipped `#sase/reads` macro (4 agents, no `task_dispatch`) is affected. Its first segment then fails with "Duplicate directive '%id' in prompt".

**Case 2: `%if::` and `%proc`.** Both compile. The bead-work path never calls `guard_typed_directives_require_admission`, and `extract_prompt_directives` strips them. A guard that says "no" is therefore ignored and the agent runs; a process never runs.

**Suggested fix:** refuse all three when the block is compiled and in the editor check. Base the swarm check on what the macro body expands to (more than one segment and no `task_dispatch`), not on a tag. Add `%if` and `%proc` to the raw-syntax refusals beside `raw_segment_separator` and `raw_fan_out`.

Case 2's launch behaviour is read from code plus a directive-extraction probe; confirm it with a test that goes through the bead-work adapter.

Seen on sase 35f95fcaf, sase-core 5e4d03fbe, sase-bob 392f904d1.

---

\## Bug

- **Location:** `sase/src/sase/bead/work_sase_block.py; sase-core/crates/sase_core/src/editor/sase_block/analyze.rs:617`

1. Define a macro `three_phase` with input `target` and the body `Draft a plan for {{ target }}.` / `---` / `%wait` + `Implement {{ target }}.` / `---` / `%wait` + `Review {{ target }}.`
2. `plan_launch_slots("+sase #three_phase(login)")` plans 3 agents.
3. `compile_sase_block_task_prompt(..., dry_run=True)` for a `bob` bead whose `sase_block` is `#three_phase(login)` succeeds with `swarm_plan: None`, and the worker's text expands to only `Draft a plan for login.`
4. The same compile accepts a block with `%if::` over a bash fence containing `exit 1`, followed by `Fix it.`; `extract_prompt_directives` leaves `Fix it.` for the worker. `%proc(bash="echo hi")` is accepted and leaves an empty task.


Anyone who puts a swarm macro other than #research_swarm, an %if:: guard, or a %proc in a Bob task's sase block. The run looks normal but does less, or more, than the block says.

## Lineage

```mermaid
flowchart TD
    n0["dev-2b: sase: Bob recipes silently drop agents from undeclared swarms and ignore %if:: and %proc [open]"]
```
