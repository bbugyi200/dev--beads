# Bead: dev-1d.1.1 — Display contract, pure core, resolver facts, and glyph family

[Bead Pages](../README.md) / [dev-1d.1](dev-1d.1.md) / dev-1d.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1d--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1d.md) · **Assignee:** `dev-1d.1.1` · **Size:** medium
**Created:** 2026-12-21 13:40:10 EST · **Closed:** 2026-12-21 14:47:45 EST
**Plan:** [202612/task\_link\_agent\_marks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_link_agent_marks.md)

## Description

contract: write the authoritative agent-mark contract and conformance vectors in bob-plugins docs, then build the pure model, shared resolver output, span end offsets, glyph CSS, and a Chromium preview, with node tests that run the vectors.

## Notes

[2026-12-21T19:33:58Z · dev-1d.1.1] PROPOSED FOLLOW-UP: Reduce docs/reference/plugins/bob-navigation-hotkeys.md below its 6,000-word reference cap — the unchanged page is at 6,026 words and keeps Bob plugins docs:check red; no direct tracker was found.

[2026-12-21T19:47:31Z · dev-1d.1.1--esc] PROPOSED FOLLOW-UP: Reconcile existing block-id-prompt and bob-navigation-hotkeys vault drift — both differed before and after the ledger-only sync. In bob-plugins, xvfb-run -a npm run smoke:obsidian -- --deployed-vault "$HOME/bob" --report /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_17/sase/repos/external/gh/bobs-org/bob-plugins/node_modules/.cache/agent-marks-1.187.44/after.json exited 1 at the all-plugin precheck on these two rows. No JSON was written. The output is in node_modules/.cache/agent-marks-1.187.44/after.log. Both isolated startup runs passed (before.json and isolated-after.json in the same directory). No other plugins were deployed.

[2026-12-21T19:47:45Z · dev-1d.1.1--esc] Verified the contract, glyph preview review, model and resolver from 4c02ed84, corrected TR15 to require a complete cached wikilink, and tested inactive agents, duplicate blocks, source precedence and unknown tones. All 70 focused tests passed. npm test passed build and inventory checks, 13,266 unit tests (28 skipped) and 55 performance tests. The protected deployment matched ancestor 913e9ca8 byte for byte. A normal sync backed up and updated only bob-ledger-tools 1.187.44. The plugin stayed enabled and synced with all three files unchanged across the second isolated smoke. Both isolated Obsidian runs passed all four editors with matching hashes and no crashes or exceptions. The all-plugin precheck failed only on the two pre-existing drifts in note 2. The docs budget error in note 1 also reproduces on the clean 913e9ca8 navigation page. No epic symbols remain.

## Dependencies

- **Blocks:** [dev-1d.1.2](dev-1d.1.2.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1d.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1d.1.1.md) | [dev-1d.1.1](dev-1d.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1d.1.1][1] | Need the phase scope, design file, decisions, and prior notes before completing this bead | 2 |
| read-by | [agent:dev-1d.1.1--esc][1] | Need the phase scope and design file, prior notes and deployment decisions to review the withheld overwrite | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1d.1.1.md

<!-- sase:referenced-by:end -->
