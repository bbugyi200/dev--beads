# Bead: dev-69.1.2 — Read steps the way the planner does, and flag three mistakes (sase-core)

[Bead Pages](../README.md) / [dev-69.1](dev-69.1.md) / dev-69.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-69.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-69.plan.md) · **Assignee:** `dev-69.1.2` · **Size:** medium
**Created:** 2027-01-01 21:10:34 EST · **Closed:** 2027-01-02 00:20:17 EST
**Plan:** [202701/recipe\_forks\_and\_steps.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/recipe_forks_and_steps.md)

## Description

steps: share one step splitter with the planner, add the cut-fork, lost-first-step and empty-branch messages, and hide directives that blocks refuse.

## Notes

[2027-01-02T05:19:55Z · dev-69.1.2] FOR LATER PHASES: message codes are fork_cut_by_step (error, range runs from the fork to the end of the --- line), step_read_as_frontmatter (error, on the first ---) and empty_fork_branch (warning). The empty_fork_branch range touches every caret position in the branch; a branch without even a space uses the one character before it. SaseBlockScanWire segments/separators now match the launch planner: segments start after frontmatter, and a frontmatter pair has no separators.

[2027-01-02T05:20:00Z · dev-69.1.2] PROPOSED FOLLOW-UP: sase has no public reason for fork_cut_by_step and step_read_as_frontmatter — _RECIPE_REASONS in src/sase/bead/_work_sase_block_errors.py lacks both codes, so from reading the code the preview refusal (and the "Can't start" chip in note-view) would show the generic "This machine can't plan the block" text. Add both once the core pin includes this phase.

[2027-01-02T05:20:06Z · dev-69.1.2] PROPOSED FOLLOW-UP: A one-agent SASE block with real frontmatter gets no editor message but is refused at launch — for "---, name: x, ---, Fix it" the swarm analysis is clean, while the single-worker analysis reports raw_segment_separator (checked on installed 0.50.0 and kept as is). Decide whether blocks should allow frontmatter or the editor should flag it.

[2027-01-02T05:20:11Z · dev-69.1.2] PROPOSED FOLLOW-UP: In recipes, %id( still completes the clan=, session= and tribe= arguments, which blocks refuse — this phase hides refused rows in the % menu only. Found by reading the code, not by running it.

[2027-01-02T05:20:17Z · dev-69.1.2] sase-core: recipe analysis and the launch planner share one step splitter (agent_launch/prompt_steps.rs); 25 cases, including indented, doubled, trailing, fenced and CRLF lines, assert that both agree. Added fork_cut_by_step, step_read_as_frontmatter and empty_fork_branch, and hid %repeat, %dispatch, %clan, %proc and %if:: from the recipe % menu. sase tool run check passed in sase-core. sase: one docs paragraph in bead-work.md; its gate stopped at symvision because the sase-bob clone was missing, then symvision passed against an opened clone and every remaining stage passed when run directly (1297 scoped tests).

## Dependencies

- **Blocks:** [dev-69.1.3](dev-69.1.3.md) ◐ · ⧖ 2027-01-01
- **Blocks:** [dev-69.1.4](dev-69.1.4.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-69.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-69.1.2/README.md) | [dev-69.1.2](dev-69.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-69.1.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-69.1.2/README.md

<!-- sase:referenced-by:end -->
