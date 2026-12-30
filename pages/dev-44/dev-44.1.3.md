# Bead: dev-44.1.3 — Name approved plans in Linked Tasks rows (sase-bob)

[Bead Pages](../README.md) / [dev-44.1](dev-44.1.md) / dev-44.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-44--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-44.md) · **Assignee:** `dev-44.1.3` · **Size:** medium
**Created:** 2026-12-29 19:57:57 EST · **Closed:** 2026-12-29 22:27:18 EST
**Plan:** [202612/bob\_bead\_approved\_plans.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_bead_approved_plans.md)

## Description

rows: In sase-bob, name a linked task's approved plans in its Linked Tasks row and tell the worker to check for one before planning related work. See Phase rows in the plan.

## Notes

[2026-12-30T01:36:06Z · dev-44.1.3] PROPOSED FOLLOW-UP: Already tracked by dev-3t — on clean sase-bob 572fdcc with PyPI sase 0.20.0, .venv/bin/mypy reports four errors in sase_api.py for delivered_by, bead_create_supports_works_on and BeadWorksOn. Type checking passes with source SASE.

[2026-12-30T03:27:18Z · dev-44.1.3] Verified approved plan references on visible Linked Tasks rows and worker guidance on draft and redo. Tests cover the five link fields, cross-project privacy, bounded reads, stable sorting and truncation, copies, digests, and no writes or reminders on approval alone during live and late checks. Confirmed a persisted incoming link renders in an isolated real SASE store. Updated both docs. sase-bob sase tool run check d298ba8c5ef5d1cbfbfd56103fed032d passed with source SASE, Rust core and the research provider (4448 passed, 186 skipped, 92.55% coverage). git diff --check passed and epic-symbols found no entries.

## Dependencies

- **Blocks:** [dev-44.1.4](dev-44.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-44.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-44.1.3/README.md) | [dev-44.1.3](dev-44.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-44.1.3][1] | Confirm the assigned phase and any new notes before closing after verification | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-44.1.3/README.md

<!-- sase:referenced-by:end -->
