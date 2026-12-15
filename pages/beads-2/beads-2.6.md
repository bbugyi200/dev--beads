# Bead: beads-2.6 — Create bobs-org/bob-sase and its bob client (new repo)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.6` · **Size:** medium
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-14 22:54:08 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

bridge-skeleton: create the repo through a gate and scaffold the bob_sase plugin on the sase-github model (entry points, config, CI); build a schema-checked BobClient with a fake-bob fixture, sase bob status, and sase bob doctor.

## Notes

[2026-12-15T03:48:15Z · beads-2.6] PROPOSED FOLLOW-UP: Re-record bob-sase fake-bob fixtures from the real bob agents contract — bob-cli had not shipped `bob agents` (phases beads-2.3/2.4/2.5) when bob-sase was scaffolded, so tests/fixtures/bob/*.json and bob_sase/models.py follow the epic plan field lists plus bob-sase-chosen names where the plan is silent (envelope keys requests/agents/agent; --task answer as a one-item requests list or a request object; bind result keys task, block_id, lane, lane_raised, replaced, changed, agent; update result changed+agent). Once bob-cli lands those verbs, re-record the fixtures against a fixture vault, reconcile any differing names, and confirm BOB_AGENTS_RELEASE (0.10.0 in bob_client.py) matches the train release that ships them. The bind-macro phase (beads-2.7) is the natural place since it first calls bind/update for real.

[2026-12-15T03:54:08Z · beads-2.6--1] Scaffold landed in https://github.com/bobs-org/bob-sase (public, default branch main; Bryan approved repo creation via gate). Copied the reviewed scaffold over GitHub's initial LICENSE commit (LICENSE now matches bob-cli's MIT text) and added sase/sase.yml declaring the guarded 'check' named tool, mirroring sase-github, so 'sase tool run check' works. 'sase tool run check' succeeded (run 809f569846a6252b80ca355d573fd073): ruff check clean, ruff format --check clean (19 files), mypy --strict clean (9 source files), 96 tests passed at 99% coverage against sase 0.18.1 from PyPI. Earlier verification: suite also passes on sase master 0.19.0; sase bob status/doctor run end-to-end via the real sase CLI; sase's plugin diagnostics report the plugin clean; wheel builds with resources. git status lists only scaffold files (.venv/caches ignored). No epic-symbol leftovers. Open PROPOSED FOLLOW-UP already on this bead: re-record fake-bob fixtures and reconcile models.py field names with the real bob agents contract once bob-cli ships it (likely in beads-2.7). CI's first run on GitHub happens after the commit is pushed and is still unverified.

## Dependencies

- **Blocks:** [beads-2.7](beads-2.7.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.6.md) | [beads-2.6](beads-2.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.10][1] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 1 |
| read-by | [agent:beads-2.6--1][2] | Confirm the recorded PROPOSED FOLLOW-UP before closing the phase | 1 |
| read-by | [agent:beads-2.7][3] | Need sibling phase notes for bob-sase context and coordination | 1 |
| read-by | [agent:research.9e.cdx][4] | Check current bridge and rollout handoff evidence | 1 |
| read-by | [agent:research.9e.cld][5] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][6] | Audit phase 6 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.grk][7] | Need proposed follow-ups that epic 2 may inherit from the bob-sase scaffold | 1 |
| read-by | [agent:research.9e.mus][8] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.6.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cdx/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.grk/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
