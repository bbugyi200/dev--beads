# Bead: dev-43.1.4 — Say which agents bob task relate starts

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.4` · **Size:** medium
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 03:33:28 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

starts_cli: In bob-cli, add `agent_starts[]` to the JSON of `bob task relate` and "starts 1 agent" to its text. Fix how both relate and capture count starts through a finished replacement. First half of dev-2q.

## Notes

[2026-12-30T08:33:28Z · dev-43.1.4--1] Implemented starts_cli (first half of dev-2q) in bob-cli: added top-level agent_starts[] JSON (omitted when empty, schema_version unchanged) and human starts output (inline copy::starts_agents + shared unnamed_starts_line) to bob task relate, updated agent_waits::find_agent_starts to match newly completed tasks along wait.through once per task for moving complete labels, added CLI tests in tests/cli/task_relate.rs and tests/cli/capture/agent_waits.rs, and updated docs/task-relations.md (MD9, §24.5) and docs/reference/json-outputs.md (5,990 words, under 6,000-word cap). Verified: sase tool run check (ToolRun e68de8adcb198cea37f4154ff62144d2 via monitor bgcykp82nv3m) exited 0 (verdict: pass, KNOWN 0, FLAKY 0); just docs-check passed (449 passed, 1 skipped); cargo fmt --all -- --check passed; sase bead epic-symbols dev-43.1.4 reported no leftovers.

## Dependencies

- **Blocks:** [dev-43.1.5](dev-43.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.4.md) | [dev-43.1.4](dev-43.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.4--1][1] | Verify phase scope, decisions, and current state before closing | 1 |
| read-by | [agent:dev-43.1.5][2] | Check upstream starts_cli delivery and contract notes for starts_notice | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.4.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.5/README.md

<!-- sase:referenced-by:end -->
