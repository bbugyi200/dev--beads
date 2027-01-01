# Bead: dev-54.1.2 — The gateway serves the recorded days

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.2` · **Size:** small
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2026-12-31 18:50:53 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

serve: add the read-only GET /api/v1/capacity/days route to sase-core's gateway, with the same login rule, size limit, and errors as GET /api/v1/capacity. Register it in the router and update the mobile contract snapshot.

## Notes

[2026-12-31T23:50:48Z · dev-54.1.2] PROPOSED FOLLOW-UP: Already tracked by dev-2g — Apollo stable Rust is still 1.95.0, so plain `sase tool run check` in sase-core stops in clippy on two untouched sase_core lines (agent_scan/index/lookup_recovery.rs:310, editor/sase_block/analyze_tests.rs, now line 764). The same gate passes with RUSTUP_TOOLCHAIN=1.100.0.

[2026-12-31T23:50:53Z · dev-54.1.2] Added GET /api/v1/capacity/days to sase-core sase_gateway (login rule, bearer fallback, 64 KiB, schema, 503 and 60 s skew match /api/v1/capacity; contract, README, mobile snapshot updated; unknown file fields are dropped). Verified: `RUSTUP_TOOLCHAIN=1.100.0 sase tool run check` passed (run 7c4e95ec87d1897faaab406fff38617a), including the router tests for both capacity routes. Commit lands through this turn finalizers. For start_recording: the route ships in the sase_gateway binary of the sase-core build, so confirm each host installs a core that includes this commit, not only the sase record commit.

## Dependencies

- **Blocks:** [dev-54.1.3](dev-54.1.3.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.2/README.md) | [dev-54.1.2](dev-54.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-54.1.2][1] | Check for bead changes before closing | 3 |
| read-by | [agent:dev-54.1.4][2] | Check whether the gateway route landed and its contract notes | 1 |
| read-by | [agent:dev-54.1.5--1][3] | Cite the landed recorder and route in the decision record | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.4/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
