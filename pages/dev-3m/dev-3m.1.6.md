# Bead: dev-3m.1.6 — Tie a typed coder launch to its plan's bead

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.6` · **Size:** medium
**Created:** 2026-12-29 10:25:32 EST · **Closed:** 2026-12-29 20:25:39 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

coder_bind: In sase, resolve `#coder:<plan>` to the plan's project, planner session and bead before macros expand, then launch it through the takeover check. See "Phase coder_bind" in the epic plan.

## Notes

[2026-12-30T01:25:29Z · dev-3m.1.6] For dev-3m.1.7: resolve a plan with sase.plan_target.resolve_plan_target(path). It returns PlanTarget: tier, project key, planner, bead (id; state open, closed, missing or unreadable; issue) and awaiting_approval (the name to pass to sase plan approve while the proposal is unanswered). It only reads. sase plan approve and the typed #coder bind (sase.agent.plan_coder_bind) use the same module. sase.main.plan_pending_diagnosis.locate_plan_candidates turns what a person typed into plan files.

[2026-12-30T01:25:34Z · dev-3m.1.6] PROPOSED FOLLOW-UP: symvision fails in a sase checkout without a linked sase-bob — it falls back to a cached copy under ~/.cache/symvision/external-repos and then reports 6 sase-bob pragmas (host_completion.py, bead_binding.py, approved_launch.py) as unreferenced. A current sase-bob does use them: with SYMVISION_EXTERNAL_REPO_PATHS set to one, the check passes. In an external sase checkout, "sase repo open sase-bob" puts the clone beside it and not in sase/repos/linked, where the Justfile looks. Not rerun on the clean base tree, but this phase does not touch those files.

[2026-12-30T01:25:39Z · dev-3m.1.6] A typed #coder:<plan> now gets its plan's project, joins the planner's session or names the bead, and passes the takeover check before anything starts. It works in the ordinary and the %if/%proc launch paths and in previews. Refused: wrong project (prints the corrected prompt), closed bead (shows why), epic plan, plan awaiting approval, bead held by an agent that may be alive, two coders for one bead. Verified: 40 new tests in tests/test_plan_coder_bind.py cover both paths, both spellings, scratch and committed plans, a dismissed planner, plan approve after a failed coder with a dismissed session, several segments and a wait. Spawning is stubbed in them; no real agent was launched. Previews of real December plans gave the right project, session and bead. sase tool run check passed (run 7f8ac52d29d9eb4456105eabd6886c83) with SYMVISION_EXTERNAL_REPO_PATHS pointing at a current sase-bob; without it symvision fails on 6 sase-bob pragmas in files this phase does not touch.

## Dependencies

- **Depends on:** [dev-3m.1.5](dev-3m.1.5.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3m.1.7](dev-3m.1.7.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md) | [dev-3m.1.6](dev-3m.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.5][1] | Sibling phase results and interfaces for the takeover phase | 1 |
| read-by | [agent:dev-3m.1.6][2] | Confirm nothing changed on the bead before closing it | 2 |
| read-by | [agent:dev-3m.1.7][3] | Check coder_bind API | 1 |
| read-by | [agent:dev-3m.1.8][4] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
