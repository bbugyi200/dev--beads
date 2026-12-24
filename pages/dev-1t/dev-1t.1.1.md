# Bead: dev-1t.1.1 — Plan model, download, and reliable answers

[Bead Pages](../README.md) / [dev-1t.1](dev-1t.1.md) / dev-1t.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.dev-1t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.research.dev-1t.plan.md) · **Assignee:** `dev-1t.1.1` · **Size:** medium
**Created:** 2026-12-23 15:30:25 EST · **Closed:** 2026-12-23 17:19:40 EST
**Plan:** [202612/obsidian\_plan\_reader.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_plan_reader.md)

## Description

model: Teach the Agent Card's gateway code to find, download, and parse the plan under review and to send decision values, and fix the three answer bugs (lost feedback, refusals shown as outages, slow approvals shown as outages).

## Notes

[2026-12-23T22:19:17Z · dev-1t.1.1--1] API for the later phases (bob-ledger-tools 1.203.0). The card loads the plan right after the gate and holds it in modal.gatePlan (modal.gatePlanLoad is the promise): { state: ready|failed|too_large|unavailable, reason, isPlan, name, tier, counts, byteSize, gateId, gateVersion, text, properties, body, data, decisions, readable }. gatePlan is null when a gate has nothing to read; isPlan is false for hitl, launch_approval and custom_gate. A decision is { id, kind: toggle|choice, ask, why, choices: [{key,label}], defaultValue, memory: [selectors]|null, quote: {kind: requested|corrects, text}|null }. Answer with modal.agentGatewaySend(view, option, feedback, values), values = { id: value }; it locks, shows progress, and repaints. Unsent feedback lives in modal.gateDraft. Refusals reach agentGatewayPaintView as its third argument. For the reader phase: until it lands, the compact card still approves a plan with decisions at the defaults, and if the download failed it sends no values, so SASE fills in the defaults as before. The docs/agent-chips.md safety cases already describe the three fixes.

[2026-12-23T22:19:22Z · dev-1t.1.1--1] PROPOSED FOLLOW-UP: Flaky test in bob-plugins — scripts/test-task-status-cycler-today-links.cjs "a pane that opens before the vault write takes the edit itself" failed once in a full test:unit run at load 17, passed in the previous full run and in 3 of 3 reruns on the same tree. This phase does not touch task-status-cycler.

[2026-12-23T22:19:27Z · dev-1t.1.1--1] PROPOSED FOLLOW-UP: CI failure in bob-cli — tools/docs/tests/test_compatibility.py (zensical and material builds) fails on master 07f81305 because docs/reference/compatibility.md now links to ../capture.md, which the compact test fixture does not include. This makes bob-plugins npm run docs:check exit 1; every earlier docs stage passes.

[2026-12-23T22:19:33Z · dev-1t.1.1--1] PROPOSED FOLLOW-UP: Flaky perf budgets in bob-plugins — scripts/test-editor-update-cpu-performance.cjs and scripts/test-ledger-tools-nav-groups-tree-performance.cjs miss CPU budgets when apollo is busy. The editor test also failed on the clean base bc37a7d0; both files passed on both trees once load dropped.

[2026-12-23T22:19:40Z · dev-1t.1.1--1] Plan model, download, option_inputs and the three answer fixes are done in bob-ledger-tools 1.203.0 and synced to the vault (byte-identical). New tests: scripts/test-ledger-tools-agent-plan.cjs, 16 pass; gateway tests 21 pass. The parser matched SASE on all 1,136 stored plan gates (419 with decisions). build:check, docs inventory and manifest validation pass. test:unit: 14,188 pass and 0 fail in the first full run; the final run had 1 failure in an unrelated flaky task-status-cycler test that passed 3 of 3 reruns. test:perf: two files missed CPU budgets under load and passed when rerun. docs:check exits 1 only on a bob-cli test failure. Not tested: a live gateway or real Obsidian, which is the verify phase.

## Dependencies

- **Blocks:** [dev-1t.1.3](dev-1t.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [dev-1t.1.4](dev-1t.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-1t.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1t.1.1.md) | [dev-1t.1.1](dev-1t.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1t.1.1--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-1t.1.3][2] | Need what phase 1 landed | 1 |
| read-by | [agent:dev-1t.1.4][3] | Need notes and outcomes from predecessor phases | 1 |
| read-by | [agent:dev-1t.1.5][4] | Need notes from earlier phases to know what landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1t.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md

<!-- sase:referenced-by:end -->
