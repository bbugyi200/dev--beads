# Bead: dev-z.3.1 — sase-bob sase\_block reader, static exposure checks, $(...) gate, and dual-read rollout

[Bead Pages](../README.md) / [dev-z.3](dev-z.3.md) / dev-z.3.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.land`
**Created:** 2026-12-20 06:52:54 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_bob_bridge.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md

<!-- sase:links:end -->

## Description

Deliver Phase 3 (dev-z.3) in sase-bob so BobClient reads v2 sase_block requests fail-closed, static analysis resolves +project overrides and dynamic output stores before qualify_exposure, $(...) blocks require explicit human gate confirmation even under approved launch authority, launch admission verifies exact block digests, and legacy #agent_plan/#agent_research tags keep working as deprecated dual-read fallbacks.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) | [dev-z.3.1](dev-z.3.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.3.1.1][1] | Need the epic decisions and design | 1 |
| read-by | [agent:dev-z.3.1.2][2] | Need parent epic scope and decisions | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md

<!-- sase:referenced-by:end -->
