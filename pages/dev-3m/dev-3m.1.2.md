# Bead: dev-3m.1.2 — Add a resume option to bob agents update

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.2` · **Size:** small
**Created:** 2026-12-29 10:25:31 EST · **Closed:** 2026-12-29 13:14:10 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

bob_resume: In bob-cli, add one dispatch-only option to `bob agents update` that moves a Failed agent note back to an active state for the same request, and refuse it everywhere else. See "Phase bob_resume" in the epic plan.

## Notes

[2026-12-29T18:14:10Z · dev-3m.1.2--1] Added dispatch-only -U/--resume <AGENT> option to bob agents update with guards, failed-result clearing, timeline entry, repeat idempotency, completion kind, unit/CLI tests, and docs/agents.md + docs/reference/cli/agents.md updates. Verified: sase tool run check (fmt, clippy, workspace tests) and just docs-check passed.

## Dependencies

- **Blocks:** [dev-3m.1.4](dev-3m.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.2.md) | [dev-3m.1.2](dev-3m.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.2--1][1] | Check current bead status and any updated instructions before closing | 1 |
| read-by | [agent:dev-3m.1.4][2] | Sibling phase results | 2 |
| read-by | [agent:dev-3m.1.6][3] | Sibling phase results and interfaces for coder_bind | 1 |
| read-by | [agent:dev-3m.1.8][4] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.2.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
