# Bead: dev-48.1.5 — Add a RESEARCH section to every bead (sase)

[Bead Pages](../README.md) / [dev-48.1](dev-48.1.md) / dev-48.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.5` · **Size:** medium
**Created:** 2026-12-30 09:00:00 EST · **Closed:** 2026-12-30 14:53:13 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

## Description

beads: the RESEARCH section in text and JSON, a checked bead-to-research link, and the /sase_new_task line.

## Notes

[2026-12-30T19:53:01Z · dev-48.1.5] PROPOSED FOLLOW-UP: tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check fails in sase on a clean copy of eebc94df25 on athena — `prettier --check` rejects the generated stub SKILL.md (prettier 3.8.1 on PATH). The scoped gate does not select it. No sase or dev bead mentions the test.

[2026-12-30T19:53:06Z · dev-48.1.5] For dev-48.1.6 and .7: `sase artifact link add bead:<id> derives-from research:<path> "<why>"` exits 1 and writes nothing when the report is missing, cannot be looked up, private or unverified. The two visibility messages do not name the report. RESEARCH prints between APPROVED PLANS and CHILDREN; JSON `research` is left out when empty. If the preferred source gives no reason, the next source that has one supplies it. sase_new_task.md changed and needs deploying at land.

[2026-12-30T19:53:13Z · dev-48.1.5] Beads show RESEARCH in text and JSON from approved plans, the epic plan and their own links; link add checks a bead-to-research link; /sase_new_task, sase_beads.md and the docs are updated. Verified: `sase tool run check` passed every stage in sase (run 2a64693056bdfbb48ec45540a55e513e, with SYMVISION_EXTERNAL_REPO_PATHS set to a current sase-bob checkout). 26 new tests cover each source, duplicates, a missing report, the hidden clone without fetching, another project, narrow wrapping, JSON, --no-links and the visibility rules. Tried on real beads: dev-z shows its plan research, and linking a missing report was refused with nothing written.

## Dependencies

- **Depends on:** [dev-48.1.3](dev-48.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-48.1.6](dev-48.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.5](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.5/README.md) | [dev-48.1.5](dev-48.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.5][1] | Check the new RESEARCH section on a phase | 3 |
| read-by | [agent:dev-48.1.7][2] | Check phase notes and outcomes before writing e2e proof tests | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.5/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
