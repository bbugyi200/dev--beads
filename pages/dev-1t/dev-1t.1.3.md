# Bead: dev-1t.1.3 — Decision controls and answer bar

[Bead Pages](../README.md) / [dev-1t.1](dev-1t.1.md) / dev-1t.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.dev-1t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.research.dev-1t.plan.md) · **Assignee:** `dev-1t.1.3` · **Size:** medium
**Created:** 2026-12-23 15:30:25 EST · **Closed:** 2026-12-23 19:06:48 EST
**Plan:** [202612/obsidian\_plan\_reader.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_plan_reader.md)

## Description

panel: Build the reader's side panel as a tested component that is not mounted yet: decision controls, answer buttons that state what they send, and the feedback box.

## Notes

[2026-12-24T00:06:29Z · dev-1t.1.3] API for the reader phase (bob-ledger-tools 1.205.0): AgentPlanPanel in 271mb-plugin-agent-plan-panel.js. panel = new AgentPlanPanel(doc, { plan: modal.gatePlan, options: view.options, values, feedback, onChange(values, id), onFeedback(text), onAnswer(option, feedback, values) }). Mount panel.el, or its parts panel.decisionsEl and panel.answerEl (each can be null) to pin the answers above the outline. onAnswer can return modal.agentGatewaySend(view, option, feedback, values): the panel locks first, stays locked if that resolves to true, and otherwise unlocks with the text and values kept and focus restored. Use panel.setLocked(true) for a changed plan; it is separate from the in-flight lock. panel.focusFeedback(), panel.values, and panel.feedback are there too. Approve is left out, with the reason shown, when decisions are unreadable or not loaded. With no options the decisions show but are read-only. The panel has no aria-live; the reader announces. Base styles are the 'Agent card plan panel' block in styles.css; every comment in that part of the file must start with 'Agent card' (test AC-card-14). scripts/agent-card-dom.cjs is the shared test DOM. The bundle has about 34 KB left under its ceiling.

[2026-12-24T00:06:34Z · dev-1t.1.3] PROPOSED FOLLOW-UP: Flaky perf budget in bob-plugins — scripts/test-block-id-prompt-task-links-api-performance.cjs 'typed keystrokes p95' misses its 12 ms budget now and then when apollo is busy (12.0 to 20.9 ms). It also missed on the clean base fbde9f18, and nothing this phase changed is loaded by it. Same family as note 4 on dev-1t.1.1.

[2026-12-24T00:06:39Z · dev-1t.1.3] PROPOSED FOLLOW-UP: bob-cli docs-check gives its cargo build 10 minutes, including time spent waiting for apollo's shared compile slot, so npm run docs:check in bob-plugins failed twice here without testing anything — tools/docs/bob_docs/sandbox.py resolve_bob_binary. Running the same cargo build beforehand in ~/.cache/bob-plugins-docs worked around it. The bob-cli test failure in note 3 on dev-1t.1.1 no longer happens: docs:check passes.

[2026-12-24T00:06:48Z · dev-1t.1.3] Built AgentPlanPanel (decision controls, answer buttons that say what they send, feedback box, one lock); nothing mounts it yet. Synced to the vault as bob-ledger-tools 1.205.0, byte-identical. On the final tree: 13 new panel tests pass, test:unit 14,234 pass and 0 fail, build, docs:gen, validate and docs:check pass. test:perf: 64 of 65 pass; the tree-index CPU budget missed once under load, then passed 5 of 5 on both this tree and the clean base. Also rendered the component in headless Chrome in light, dark and forced colors at two widths, and checked screen-reader names, arrow keys, Ctrl+Enter and focus after unlocking. Not tested: real Obsidian, which is the verify phase.

## Dependencies

- **Depends on:** [dev-1t.1.1](dev-1t.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [dev-1t.1.4](dev-1t.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-1t.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.3/README.md) | [dev-1t.1.3](dev-1t.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1t.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-1t.1.4][2] | See the handoff format and follow-ups earlier phases recorded | 2 |
| read-by | [agent:dev-1t.1.5][3] | Need notes from earlier phases to know what landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md

<!-- sase:referenced-by:end -->
