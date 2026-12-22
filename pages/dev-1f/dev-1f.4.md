# Bead: dev-1f.4 — sase bob evidence relink for backfill and repair (sase-bob)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.4` · **Size:** small
**Created:** 2026-12-21 13:45:06 EST · **Closed:** 2026-12-21 16:58:36 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

relink: add `sase bob evidence relink (-a STEM | -A) [-n] [-j]`. It re-resolves stored evidence through the harvest-links helper and rewrites only link suffixes, through `bob agents relink` with expect guards. It is idempotent, and --dry-run shows the diff.

## Notes

[2026-12-21T21:58:27Z · dev-1f.4] PROPOSED FOLLOW-UP: sase-bob full suite has 135 pre-existing failures+errors identical with and without the relink change (sase 0.19.0 source checkout vs expectations, e.g. test_task_types validate_task_type_spec digest and test_macro_workflow AttributeErrors); needs a version-skew triage task bead

[2026-12-21T21:58:36Z · dev-1f.4] Implemented sase bob evidence relink (-a STEM | -A) [-n] [-j] in sase-bob: new relink.py core (ledger-then-agent_meta project keys, resolver diff via harvest-links helper, bob agents relink with expect guards, idempotent), BobClient.relink over stdin -L -, AgentNote.evidence_links, CLI evidence noun, docs/commands.md section. Verified: 17 new tests/test_relink.py pass (dry-run writes nothing, only changed suffix rewritten, expect-mismatch skipped, no-project-key skipped, -A covers dispatch+manual, idempotent, moved-report pin diff); ruff, ruff format, mypy strict clean; touched-area suites (296 tests) pass; full-suite 135 failures byte-identical to clean base (pre-existing version skew, recorded as PROPOSED FOLLOW-UP). No epic-symbol entries remain.

## Dependencies

- **Depends on:** [dev-1f.3](dev-1f.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-1f.5](dev-1f.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md) | [dev-1f.4](dev-1f.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.4][1] | check notes and remaining work | 3 |
| read-by | [agent:dev-1g--esc_7c7d4920][2] | Coordinate dev-1g rollout with the dev-1f install gate | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
