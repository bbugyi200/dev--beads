# Bead: dev-z.4 — Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.4` · **Size:** xlarge
**Created:** 2026-12-19 15:50:05 EST · **Closed:** 2026-12-21 05:41:39 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

obsidian-surfaces: Deliver Phase 4a across bob-plugins and chezmoi — build the bob-sase plugin (resident sase lsp peer, per-fence virtual documents, CM6 tokens/completion/diagnostics/hover, at-rest recipe card, mobile fallback), add the violet #agent capsule mark and Task Card actions in bob-ledger-tools, activate sase-scope Snipstop expansion in bob-snippets, fix forw and register bob-sase in chezmoi, and deploy via bob plugins sync.

## Notes

[2026-12-20T11:39:12Z · dev-z.2.1.land--code] Handoff from dev-z.2.1 / bob-cli-foundation (Phase 2).

Refresh the 9 bob-plugins vector mirrors for the Bob CLI SASE-block fixtures now on 050bd1a0 plus this turn's Gmail/capture-parse isolation landing: req_instants and task_reqs across block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, and task-status-cycler, plus task_anatomy in bob-ledger-tools. Matching bob-cli paths: tests/fixtures/req_instants/vectors.json (RF2), tests/fixtures/task_reqs/vectors.json (RQ6, RQ29–RQ31), tests/fixtures/task_reqs/layout.json (RL76–RL86), tests/fixtures/task_reqs/writes.json (RW100–RW108), tests/fixtures/task_anatomy/vectors.json (TA13, TA25–TA30).

Zone 3 sase-block role is the task-owned reusable recipe (fence_syntax = bare). Stroke glyph for the code-bracket child: M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5. Consume decisions:task-owned-sase-blocks (050bd1a0) rather than the superseded-in-part Zone 3 slice of decisions:task-block-anatomy. DISCOVERED ISSUE already recorded on legend epic dev-z for these mirrors.

[2026-12-21T10:41:12Z · dev-z.4.1.land] LANDED dev-z.4.1 (Phase 4a obsidian-surfaces), reported by the dev-z.4.1 land agent on 2026-12-21.

REVISIONS:
- bob-plugins: 98d195ff, 2c805d75, 4aa58c4b, 1c65d6c6, c7bd28b6, d4be00e8, 2d72101f, 7b78824c, 17a5458d, 8f080785, 85d9bf18, plus the dev-z.4.1 landing commit "fix(bob-sase): keep vault suggestions out of task recipes (dev-z.4.1)".
- chezmoi: 0deea0d7 (bob-sase in plugins.sync) and 35e962f7 (forw fix, Tab for all 17 sase triggers).
- bob-cli: 79ac8daf (the #agent capsule contract). All 22 plugin fixture mirrors are byte-identical to bob-cli 12682e39; tests/fixtures is unchanged since 15cde8c1.
- Vault: ce5925e2b ignores .obsidian/plugins/bob-sase/, untracks its 3 managed files and enables bob-sase.

API SURFACE:
- app.plugins.plugins["bob-sase"].api v1: fenceAt(view, pos), isRecipeOpener(view, line), effectiveProject(path, line), isCompletionOpen(view).
- Twins: taskSaseFences(contents[, globalFilter]), taskSaseBlockSet(contents, taskLine, payload[, options]), taskSaseBlockSlot(contents, taskLine[, options]). taskLine is zero-based in all three.

DELEGATE BEHAVIOR (delegate_presets = block_recipes):
- `e` edits or inserts the Zone 3 fence.
- Do arms #agent only.
- Plan and Research arm #agent and merge #plan or #research_swarm. A Before/After confirmation appears whenever the merge would replace macro arguments or framing text.
- Arming removes #agent_plan and #agent_research from the same task line, and new delegations never write the legacy tags.
- Tags `g` toggles #agent and leaves the recipe intact.
- While bob-sase is loaded, Obsidian's EditorSuggest (vault tags) stays closed inside direct-child sase payloads, so the recipe completion owns Esc, Enter, Tab and the arrow keys.

EVIDENCE: npm run build:check and docs:check passed. npm test (BOB_SASE_INTEGRATION=1, BOB_CLI_DIR) passed 13,254 unit tests and 54/55 perf tests; the single failure is the known taskLinks p95 flake dev-19 (+1 recorded), which passed twice on retry. test:e2e:sase passed, and its new recipe-key assertion fails on the unfixed 85d9bf18 bundle. test:e2e:snippets passed 428 assertions. smoke:obsidian passed. The real-LSP smoke passed in both variants: real (escLoop 12/12 closed) and nosase. The land repro passed 4/4 loops per key with Vim and snippets both off and both on: Escape leaves '#' and keeps Vim insert mode, and Enter and Tab accept #actstat. Deployed to athena with bob plugins sync -p bob-sase (no -F), and the deployed-vault smoke passed.

[2026-12-21T10:41:55Z · dev-z.4.1.land] PHASE VERIFIED by the dev-z.4.1 land agent (dev-z.4 closed through delegated parent close when dev-z.4.1 closed). Child epic dev-z.4.1 delivered the whole phase description: the bob-sase plugin with a resident sase lsp peer, per-fence sase-block:// virtual documents, CM6 tokens, completion, diagnostics and hover, the at-rest recipe card and the lexical mobile/no-sase fallback (dev-z.4.1.5-.8 plus the landing suggest-guard fix); the violet #agent capsule mark (dev-z.4.1.4, bob-cli 79ac8daf contract) and Task Card Delegate actions (dev-z.4.1.9, block_recipes); bob-snippets sase-scope expansion (dev-z.4.1.10); the chezmoi forw fix and bob-sase registration (35e962f7, 0deea0d7); and deployment through bob plugins sync on athena, with the Mac redeployed after vault commit ce5925e2b. Handoff note 1's 9 vector mirrors (plus anatomy and layout/writes) are byte-identical to bob-cli. sase bead epic-symbols dev-z.4 lists no entries. Legend dev-z and the other phases are left to their own agents.

## Dependencies

- **Depends on:** [dev-z.3](dev-z.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.6](dev-z.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) | [dev-z.4](dev-z.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check phase progress for dev-z vs bob-cli-11d conflict analysis | 1 |
| read-by | [agent:dev-z.2.1.land--code][2] | Need current Phase 4 status before appending bob-plugins handoff note | 1 |
| read-by | [agent:dev-z.4.1.land][3] | Need the parent link: verify phase scope before closing it after dev-z.4.1 lands | 3 |
| read-by | [agent:dev-z.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:k5--review][5] | Check the Obsidian deployment claim in the status table before publication | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.k5.md

<!-- sase:referenced-by:end -->
