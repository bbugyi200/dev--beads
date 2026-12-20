# Bead: dev-z.1.1.7 — Pin landed core and carry dispatch metadata into the host

[Bead Pages](../README.md) / [dev-z.1.1](dev-z.1.1.md) / dev-z.1.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.7` · **Size:** medium
**Created:** 2026-12-19 16:01:28 EST · **Closed:** 2026-12-19 19:54:00 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

## Description

host-contract: Ratchet sase to the landed core, propagate task_dispatch through frontmatter, plugin, macro and workflow loaders, and bind bead_id in the actual Jinja execution context.

## Notes

[2026-12-20T00:53:48Z · dev-z.1.1.7--1] PROPOSED FOLLOW-UP: sase symvision sase-bob URI pragma check fails on clean base too — `sase tool run check` in sase checkout stops at lint (symvision): bead_binding.py/approved_launch.py URI pragmas for https://github.com/bobs-org/sase-bob.git do not reference BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status; failing files are NOT in this phase commit and sase/repos/linked/sase-bob is absent in this workspace; same failure already recorded on dev-z.1.1.6 as reproducing identically on clean sase HEAD.

[2026-12-20T00:54:00Z · dev-z.1.1.7--1] Host-contract verified: sase pinned at c971c17c with task_dispatch (parse/validate, Macro/Workflow carry, frontmatter round-trip, loader retention) and bead_id binding in _build_named_args, runtime vars, and rendered prompts. Fixed mypy loop-var reuse in task_dispatch.py; targeted suites pass (10 dispatch-host, 23 macro/frontmatter/schema, 18 workflow/exec-env) plus retention/invalid-rejection probe. Full check stops at pre-existing symvision sase-bob URI pragma failure, identical on clean base per dev-z.1.1.6 follow-up; recorded as PROPOSED FOLLOW-UP. Epic-symbols clean.

## Dependencies

- **Depends on:** [dev-z.1.1.5](dev-z.1.1.5.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.1.1.6](dev-z.1.1.6.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.1.1.8](dev-z.1.1.8.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.1.1.9](dev-z.1.1.9.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.7.md) | [dev-z.1.1.7](dev-z.1.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.10][1] | Understand host contract for swarm-launch | 1 |
| read-by | [agent:dev-z.1.1.11.land][2] | Review parent epic dev-z.1.1 descendants before resumed landing | 1 |
| read-by | [agent:dev-z.1.1.7--1][3] | Need the phase scope and design file | 4 |
| read-by | [agent:dev-z.1.1.9][4] | Check documented clean-base check failures | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.7.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.9/README.md

<!-- sase:referenced-by:end -->
