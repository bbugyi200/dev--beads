# Bead: dev-1t.1.4 — Card row, reader, keys, styles, and docs

[Bead Pages](../README.md) / [dev-1t.1](dev-1t.1.md) / dev-1t.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.dev-1t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.research.dev-1t.plan.md) · **Assignee:** `dev-1t.1.4` · **Size:** medium
**Created:** 2026-12-23 15:30:25 EST · **Closed:** 2026-12-23 20:18:03 EST
**Plan:** [202612/obsidian\_plan\_reader.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_plan_reader.md)

## Description

reader: Put the Read plan row on the card and widen the card into the reader, with every loading and failure state, keyboard control, a screenshot preview, and the docs.

## Notes

[2026-12-24T01:17:37Z · dev-1t.1.4] Handoff for the verify phase (bob-ledger-tools 1.207.0, deployed to the vault, byte-identical). The reader is AgentPlanReader in 271mc-plugin-agent-plan-reader.js; the card holds it as modal.planReader and calls sync(problem) after every gate or plan change. Useful selectors: .bob-agent-plan-row, .bob-agent-plan-read, .modal.bob-agent-card-modal.is-reading, .bob-agent-plan-page, .bob-agent-plan-review, .bob-agent-plan-answers, .bob-agent-plan-status (role=status), .bob-agent-plan-outline-item, .bob-agent-plan-foot. scripts/preview-agent-plan-reader.cjs draws 25 cases in headless Chrome (333 pictures, --only NAME, --out DIR); scripts/agent-plan-harness.cjs has the shared synthetic plan, gate and gateway. NOT tested: real Obsidian. Look there at: the close button against the Needs you pill on the compact card (they touch in the preview, whose modal header is only an imitation), Esc and Ctrl+[ through Obsidian itself, and the clipboard.

[2026-12-24T01:17:42Z · dev-1t.1.4] PROPOSED FOLLOW-UP: Flaky CPU budgets in bob-plugins when apollo is busy — scripts/test-editor-update-cpu-performance.cjs "synthetic editor updates" failed 2 of 4 runs on clean base 10cd6022 and 1 of 4 on this change, with equal best times; api.taskLinks typed keystrokes (tracked by dev-19) also failed on the clean base. A later full test:perf run on the final tree passed 66 of 66.

[2026-12-24T01:17:47Z · dev-1t.1.4] PROPOSED FOLLOW-UP: Split docs/agent-chips.md in bob-plugins — the page sits right at the docs site cap of 6,000 words, so the next addition fails docs:check. The Agent Card half could be its own page. This phase put the reader docs in docs/agent-plan-reader.md for that reason.

[2026-12-24T01:17:51Z · dev-1t.1.4] PROPOSED FOLLOW-UP: Link the public plan review study back to its docs page — docs/agent-plan-reader.md in bob-plugins now links 202612/obsidian_plan_review/obsidian_plan_review.md, and the research index and report should link back. The phase plan said not to edit the research repository.

[2026-12-24T01:18:03Z · dev-1t.1.4] Plan row, reader, keys, styles, preview and docs are done in bob-plugins (bob-ledger-tools 1.207.0) and deployed to the vault, byte-identical. Checked on the tree merged with a328da09: test:unit 14,318 tests, 0 failures; test:perf 66 of 66; build --check, manifests, docs inventory and docs:check pass; the preview drew 333 pictures (25 cases, 3 widths, light/dark/forced colors) with no faults. Looked at contact sheets of the pictures and fixed what was wrong: overlapping controls below 900px, missing button outlines in forced colors, a window that scrolled under its close button. All 1,137 stored plans opened in the reader with readable decisions (counts only, test DOM). The bundle limit was raised to 12,731,400 by the repo formula, because this and a328da09 together passed it by 3.6 KB. The reader docs are a new page, docs/agent-plan-reader.md, because agent-chips.md is at the site word cap. Not tested: real Obsidian and a real gateway (verify phase).

## Dependencies

- **Depends on:** [dev-1t.1.1](dev-1t.1.1.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [dev-1t.1.2](dev-1t.1.2.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [dev-1t.1.3](dev-1t.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [dev-1t.1.5](dev-1t.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-1t.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.4/README.md) | [dev-1t.1.4](dev-1t.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1t.1.3][1] | Need consumer phase scope | 1 |
| read-by | [agent:dev-1t.1.4][2] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-1t.1.5][3] | Need notes from earlier phases to know what landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md

<!-- sase:referenced-by:end -->
