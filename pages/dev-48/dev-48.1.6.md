# Bead: dev-48.1.6 — Give swarm and Bob agents the exact lines (sase-research-artifacts, sase-bob)

[Bead Pages](../README.md) / [dev-48.1](dev-48.1.md) / dev-48.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.6` · **Size:** small
**Created:** 2026-12-30 09:00:01 EST · **Closed:** 2026-12-30 16:06:12 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

## Description

prompts: move the swarm planner to the research field, add the lead's bead link, and drop the false sentence.

## Notes

[2026-12-30T21:06:12Z · dev-48.1.6--1] Completed phase prompts (lead_link=yes, reason_key=why): updated research_plan.md step 8 (research: ref/why entry, good/bad examples, research-inert-field fallback to links:, never both, private-refusal handling), research_swarm.md (dropped false link-derivation sentence from lead and linker prompts; added lead step 6 sase artifact link add bead:<bead_id> derives-from research:<path>), docs/macros.md, and tests/test_macro_loading.py in sase-research-artifacts; updated PLAN_RULE (leaving REPORT_RULE verbatim), tests/test_draft.py, docs/dispatch.md, and docs/bob-contracts.md in sase-bob. Verified sase bead epic-symbols dev-48.1.6 (none), sase-research-artifacts sase tool run check (ToolRun 33a348f7f2e5145cd7fce9df48a0fdc3: ruff, mypy, 233 passed, exit 0), and source-paired sase-bob sase tool run check (ToolRun fab43ab9c3b9127cabb6e8f7ca350458: ruff check/format, mypy, 4705 passed, 92.74% cov, exit 0) via monitor ntbkarvz06fb (ToolRun 71e552887ac1e4260d6a08e217b44e5b).

## Dependencies

- **Depends on:** [dev-48.1.1](dev-48.1.1.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-48.1.3](dev-48.1.3.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-48.1.5](dev-48.1.5.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-48.1.7](dev-48.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.6](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.1.6.md) | [dev-48.1.6](dev-48.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.6--1][1] | Verify current phase bead state, scope, and notes before closing | 1 |
| read-by | [agent:dev-48.1.7][2] | Check phase notes and outcomes before writing e2e proof tests | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.1.6.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
