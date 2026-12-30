# Bead: dev-43.1.5 — Show the started agents in Obsidian's relate notice

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.5` · **Size:** small
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 03:47:18 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

starts_notice: In bob-plugins, add "starts 1 agent" to the notice that follows a closing label which moves dependent tasks. Second half of dev-2q.

## Notes

[2026-12-30T08:47:18Z · dev-43.1.5] Implemented starts_notice (second half of dev-2q) in bob-plugins (bob-navigation-hotkeys 2.153.0): counted object entries of report.agent_starts in relationMovePreviewSummary (src/428c-relation-move-preview.js, omitted from confirmation nonce and zeroed for cancel/missing/malformed), appended agentWaitCopyStarts(count) right after ✓ completed in formatRelationMoveSuccessNotice (src/429b-relation-move-commit.js) using the applied report, added unit/commit tests in scripts/test-navigation-relation-move-commit.cjs (0/1/2 starts, missing/malformed key, cancel, post-preview count changes without re-confirming), updated docs/agent-waits.md and regenerated docs inventory. Verified: npm ci, npm run build, npm run validate (15/15), npm test (unit + 75 perf pass), npm run docs:check (all gates pass; 449 passed, 1 skipped), isolated pre-sync Obsidian smoke check (PASS, 446 ms, 73.9 MiB), bob plugins sync --repo $PWD --no-pull --dry-run and sync without -F (15/15 synced), post-sync Obsidian smoke gate against /home/bryan/bob (PASS, 335 ms, 76.8 MiB), real-Obsidian relation-move e2e and agent-waits e2e (PASS), and live bob-cli db8562c6 bridge verification. sase bead epic-symbols dev-43.1.5 reported no leftovers.

## Dependencies

- **Depends on:** [dev-43.1.4](dev-43.1.4.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-43.1.6](dev-43.1.6.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.5/README.md) | [dev-43.1.5](dev-43.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.5][1] | Check if bead state or notes changed before closing | 2 |
| read-by | [agent:dev-43.1.6][2] | See what earlier phases landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.6/README.md

<!-- sase:referenced-by:end -->
