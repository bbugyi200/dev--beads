# Bead: dev-48.1.3 — Read, link and check a plan's research (sase)

[Bead Pages](../README.md) / [dev-48.1](dev-48.1.md) / dev-48.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.3` · **Size:** medium
**Created:** 2026-12-30 09:00:00 EST · **Closed:** 2026-12-30 11:04:13 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

## Description

plans: one shared parser, the reason on the derived link, and checks for missing, unread and private reports.

## Notes

[2026-12-30T16:03:45Z · dev-48.1.3] For dev-48.1.4/.5/.6: sase.sdd.plan_research.plan_research_entries(frontmatter) returns (ref, why) tuples from raw frontmatter; validated plans carry plan.research_entries in the same order as plan.research. sase.sdd.repo_visibility.source_visible_from(source_url, destination_url) is the shared public/private rule: True, False (private source, public destination) or None (unverified). sase.artifact_cli.references.resolve_cli_document(ref) looks in the local checkout, then the hidden clone, and may fetch, so bead reads must not use it. Host codes on tales and epics: research-missing and research-private (errors), research-unread and research-unchecked (warnings). Use with_host_diagnostics() to add diagnostics without failing on warnings.

[2026-12-30T16:03:49Z · dev-48.1.3] PROPOSED FOLLOW-UP: legend-research-self-created misses a report in a brand-new directory — git status lists the new directory, not its files, so _is_same_turn_created in sase plan_research_host.py finds no match and a legend can cite research written in the same turn. Tales and epics already pass new_directories=True; legends were left as they behaved before, as the plan asked.

[2026-12-30T16:03:53Z · dev-48.1.3] PROPOSED FOLLOW-UP: in a sase checkout opened from another project, the check gate fails at lint (symvision) with "external repository sase-bob does not reference symbol" for 8 URI pragmas, because it looks for sase-bob only under sase/repos/linked. It passes unchanged with SYMVISION_EXTERNAL_REPO_PATHS set to a current sase-bob checkout.

[2026-12-30T16:04:13Z · dev-48.1.3] Verified in sase on core pin 9c5844c2: one research parser feeds the approval screen, validated plans and the derived link, which now carries each entry's why (plain strings keep the old text, so their link IDs hold). Tales and epics are checked in propose, and in validate inside an agent session, for missing, other-project, private, unread and unverifiable reports; legends keep their codes and now also find reports in the hidden clone. New tests cover every table row on tale and epic, the hidden clone, an offline clone and a legend. Gate: 'sase tool run check' passed every stage up to symvision, which failed only for lack of a current sase-bob checkout and passes with one. I ran the remaining stages separately: docs contract, SASE validation, committed plans and docs build pass; test-scoped had 13221 passed and 1 failed, the known deep-path failure dev-t. sase/artifact_relations.json was regenerated because the new core adds bead as a derives-from source.

## Dependencies

- **Depends on:** [dev-48.1.2](dev-48.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-48.1.4](dev-48.1.4.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-48.1.5](dev-48.1.5.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-48.1.6](dev-48.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.3/README.md) | [dev-48.1.3](dev-48.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-48.1.4][2] | Need what the previous phase landed | 2 |
| read-by | [agent:dev-48.1.5][3] | Baseline read time | 3 |
| read-by | [agent:dev-48.1.7][4] | Check phase notes and outcomes before writing e2e proof tests | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.3/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.4/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.5/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
