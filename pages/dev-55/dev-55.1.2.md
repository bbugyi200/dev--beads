# Bead: dev-55.1.2 — Accept %sase:auto and save a real machine name

[Bead Pages](../README.md) / [dev-55.1](dev-55.1.md) / dev-55.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.2` · **Size:** medium
**Created:** 2026-12-31 17:09:03 EST · **Closed:** 2026-12-31 20:11:24 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

## Description

resolve: teach bob-cli's capture grammar the word auto, turn it into a real machine once per capture, and report the pick in previews and results.

## Notes

[2027-01-01T01:11:24Z · dev-55.1.2] Implemented grammar 69 in bob-cli. Inline, indented and fenced auto requests become real names before writes. One request snapshot covers replanning, and earlier agent items count against their machines. Both output modes explain the pick. Verified sase tool run check (83588e86f5e7206a71f892e9a92c2cd6, 19,173 passed, 6 ignored), just docs-check with this build (c144d9e4054d467d8c249bbc37b0df68, 450 passed), git diff --check and no epic symbols. Temporary vault and stub gateways confirmed apollo at 40% free, excluded hypnos, queue choice, existing recipe preserved, offline fallback warning, no @auto written, and no preview fetch or capacity lock. Local debug timing smoke test (40 alternating samples per form, small vault, median/p95 ms) named vs auto parse 23.7/30.3 vs 23.4/26.8 and preview 45.5/52.7 vs 45.3/54.6. The expand phase owns the formal benchmark and shortcut/menu changes.

## Dependencies

- **Depends on:** [dev-55.1.1](dev-55.1.1.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-55.1.3](dev-55.1.3.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.2/README.md) | [dev-55.1.2](dev-55.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-55.1.3][2] | See what the previous phase landed | 1 |
| read-by | [agent:dev-55.1.5][3] | Check earlier phase notes before turn-on | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.3/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
