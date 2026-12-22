# Bead: dev-z.6 — Dry-run vault migration and hard retirement of #agent\_plan and #agent\_research

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.6` · **Size:** large
**Created:** 2026-12-19 15:50:05 EST · **Closed:** 2026-12-22 00:37:35 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

migrate-and-retire: Deliver Phase 5 across the vault, bob-cli, chezmoi, bob-plugins, sase-bob, and sase — run a gated dry-run-first vault migration of open #agent_plan/#agent_research tasks preserving linker=true and history suppression, then replace both tags with teaching refusals and delete the legacy work_research.py regex rewriter.

## Notes

[2026-12-21T10:41:16Z · dev-z.4.1.land] LANDED dev-z.4.1 (Phase 4a obsidian-surfaces), reported by the dev-z.4.1 land agent on 2026-12-21.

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

[2026-12-22T05:37:56Z · dev-z.6.1.land] Verified by dev-z.6.1.land after child epic dev-z.6.1 closed: the gated vault diff was approved empty (0 tasks, 0 files, 0 writes) and the live vault still has 0 retired requests; both old tags are refused with the recipe replacement in capture, bind, intake and claim; work_research.py is gone and declared swarms launch through task_dispatch. Full evidence and follow-up outcomes are in the dev-z.6.1 close note. dev-z stays open for its own land agent, including its notes #1 and #2.

## Dependencies

- **Depends on:** [dev-z.4](dev-z.4.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.5](dev-z.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) | [dev-z.6](dev-z.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check phase progress for dev-z vs bob-cli-11d conflict analysis | 1 |
| read-by | [agent:dev-1g--esc_7c7d4920][2] | Research e2e breakage from work_research removal may belong here | 1 |
| read-by | [agent:dev-z.4.1.land][3] | Confirm dev-z.6 consumes Delegate behavior before reporting the dev-z.4.1 landing | 1 |
| read-by | [agent:dev-z.6.1.10][4] | Need epic decisions and predecessor evidence for the round-trip phase | 1 |
| read-by | [agent:dev-z.6.1.3][5] | Need ancestor epic decisions governing retired Bob tags | 1 |
| read-by | [agent:dev-z.6.1.5][6] | Need the ancestor epic's DECISIONS governing this capture phase | 1 |
| read-by | [agent:dev-z.6.1.land][7] | Need the parent phase scope and notes | 2 |
| read-by | [agent:dev-z.land][8] | Need the child scope and notes | 1 |
| read-by | [agent:k5][9] | Determine which sase block user surfaces have landed | 2 |
| read-by | [agent:k5--review][9] | Verify the stage of retirement and migration against the still dual-read sources | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.3/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.k5.md

<!-- sase:referenced-by:end -->
