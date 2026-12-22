# Bead: dev-z.6.1.4 — Make Bob identify and refuse retired requests in either tag order

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.4` · **Size:** medium
**Created:** 2026-12-21 07:31:51 EST · **Closed:** 2026-12-21 10:58:10 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

request-safety: Keep retired spellings visible to the v2 reader for refusal, guard binding and prove mixed tags cannot launch as bare requests.

## Notes

[2026-12-21T15:58:10Z · dev-z.6.1.4] Bob v2 requests report a retired mode in either tag order (including #agent first), keep the sase block, and skip near-miss/code decoys. bind refuses retired_agent_tag before any write, consumes only #agent, leaves already-linked replay bytes including leftover retired tags, and keeps explicit --mode plan/research for valid #agent binds. Debug bob JSON for both mixed orders is a sase-bob retired_tag_refusal signal. just check, just docs-check, and git diff --check passed.

## Dependencies

- **Depends on:** [dev-z.6.1.3](dev-z.6.1.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-z.6.1.5](dev-z.6.1.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.4/README.md) | [dev-z.6.1.4](dev-z.6.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need landed evidence and notes for the round-trip matrix | 1 |
| read-by | [agent:dev-z.6.1.4][2] | Need the phase scope and design file | 6 |
| read-by | [agent:dev-z.6.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][4] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
