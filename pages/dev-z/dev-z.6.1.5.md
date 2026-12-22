# Bead: dev-z.6.1.5 — Retire both tags from Bob capture and the writable catalog

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.5` · **Size:** medium
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 12:52:16 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

retire-capture: Teach both replacements across capture and config, update Rust catalog vectors, help and docs, and verify capture performance.

## Notes

[2026-12-21T17:51:58Z · dev-z.6.1.5] PROPOSED FOLLOW-UP: Run the current-versus-installed Bob release A/B on reference Mac once its Bob CLI checkout is open through SASE; installed Mac Bob reports grammar 52, so only baseline Mac timings were possible, while the Athena release A/B passed the >20% p95 guard.

[2026-12-21T17:52:16Z · dev-z.6.1.5] Retired both tags from Bob capture and the writable catalog, added stable no-rewrite diagnostics, updated docs/config/vectors, and verified just check, just docs-check, focused capture regressions, and git diff --check. Athena release A/B showed no >20% p95 regression; Mac baseline was recorded and the current-versus-installed Mac A/B is noted as a follow-up because the installed Mac binary is grammar 52 and no SASE-open Bob checkout was available there.

## Dependencies

- **Depends on:** [dev-z.6.1.4](dev-z.6.1.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-z.6.1.7](dev-z.6.1.7.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-z.6.1.9](dev-z.6.1.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md) | [dev-z.6.1.5](dev-z.6.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need landed evidence and notes for the round-trip matrix | 1 |
| read-by | [agent:dev-z.6.1.5][2] | Need the phase scope, design file, and prior notes before completing this phase | 2 |
| read-by | [agent:dev-z.6.1.7][3] | Need what retire-capture already changed so tag-config does not redo it | 1 |
| read-by | [agent:dev-z.6.1.8][4] | Need retired tags and new Bob grammar/vectors | 1 |
| read-by | [agent:dev-z.6.1.land][5] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][6] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
