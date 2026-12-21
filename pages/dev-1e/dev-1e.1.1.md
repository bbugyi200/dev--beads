# Bead: dev-1e.1.1 — Author SASE marker spans and the safe edit in bob-cli

[Bead Pages](../README.md) / [dev-1e.1](dev-1e.1.md) / dev-1e.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.md) · **Assignee:** `dev-1e.1.1` · **Size:** medium
**Created:** 2026-12-21 13:16:27 EST · **Closed:** 2026-12-21 14:59:35 EST
**Plan:** [202612/sase\_capture\_directive.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_capture_directive.md)

## Description

bob: Have Bob identify the marker and validate one shared edit for typing and menu completion. Publish tested JSON examples.

## Notes

[2026-12-21T19:30:35Z · dev-1e.1.1] PROPOSED FOLLOW-UP: bob-cli docs-check lint fails on clean master (ba5652bd) — docs/reference/plugins/bob-navigation-hotkeys.md 6026/6000 (error) and docs/develop/plugins/plugin-apis.md 10737/8000 (warning). Unrelated to %sase: work; already recorded on dev-z.6.1.9.

[2026-12-21T19:30:50Z · dev-1e.1.1] Pictured paired timing (Linux, empty config, 2 warmup + 20 runs). Installed /home/bryan/.cargo/bin/bob: rewrite p50 5.61 p95 10.3, complete 6.23/7.12, parse 5.98/7.14. New release bob: rewrite 5.68/6.41, complete 6.23/7.34, parse 5.97/7.39. No >20% regression vs this machine installed. Mac p95 budgets remain Mac-phase.

[2026-12-21T19:59:35Z · dev-1e.1.1--1] Verified pictured rewrite [27,27) se:  cursor 31; complete %sase: replacement %sase:  cursor_after 31; parse grammar 53 directive [24,30) empty payload [31,31). Trailing % appends SASE after Tag; %s/%s3 stay Schedule; URL-only and leading % omit the row. Pictured paired timing vs installed had no >20% regression. just check failed on missing SaseDirectiveExpansion in lib tests; re-exported under cfg(test). cargo fmt --check, just lint, and cargo test --workspace --no-fail-fast all green. docs-check word-budget is pre-existing on master (PROPOSED FOLLOW-UP citing dev-z.6.1.9). epic-symbols clean. Landing SHA is the bob-cli commit this turn creates.

## Dependencies

- **Blocks:** [dev-1e.1.2](dev-1e.1.2.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.1.md) | [dev-1e.1.1](dev-1e.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.1--1][1] | Need the phase scope, status, and notes after just check failed | 2 |
| read-by | [agent:dev-1f.2][2] | Check whether the existing Bob CLI docs budget warning already has a tracking task | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md

<!-- sase:referenced-by:end -->
