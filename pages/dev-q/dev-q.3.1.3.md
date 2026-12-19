# Bead: dev-q.3.1.3 — Cut over sase Python catalog, session, CLI, and sase doctor

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.3` · **Size:** medium
**Created:** 2026-12-18 11:39:40 EST · **Closed:** 2026-12-18 21:09:57 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Previously Closed

> ↺ Closed 2026-12-19T00:45:39Z · done
>
> (none)
>
> Reopened 2026-12-19T01:10:12Z by an epic work preclaim

## Description

sase-catalog-cli-doctor: ratchet sase-core-revision.txt, update validate_sase_core_rs, delete snippet_config_yaml.py and duplicate Python parsers, rewire snippet catalog/mutation/session/watcher/prompt-bar expansion onto snipstop-core, add --scope to sase snippet CLI, remove ace.snippets and ace.snippet_config_path defaults/schema, add checks_config_retired.py check, and pass sase tool run check.

## Notes

[2026-12-19T00:45:20Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Fix clean-base _pending_space_prefill regression in invalidate_prompt_session — commit 65fd0273c7 (sase-209.3) inserted cancel_relaunch_hold_preparations() directly above the _pending_space_prefill = None block in src/sase/ace/tui/actions/agent_workflow/_types.py, breaking tests/ace/tui/test_space_prefill.py::test_late_prefill_dropped_after_dismissal on origin/master (18e8ebf25c).

[2026-12-19T00:45:25Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Fix clean-base Rich column-80 wrap in test_publication_without_target_warns_but_keeps_primary_successful — deep checkout paths wrap in stdout (externa l/projects/sase) and miss the cwd string assertion in tests/test_commit_workflow_publication_outcomes.py.

[2026-12-19T00:45:30Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Scrub GIT_EDITOR in tests/_conftest_environment.py — non-interactive agent shells export GIT_EDITOR=false, causing 18 clean-base git rebase --continue test failures unless unset (env -u GIT_EDITOR passes all 18).

[2026-12-19T00:45:34Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Split src/sase/bead/relaunch_hold.py (1192 lines vs 1000-line toobig limit) — pre-existing toobig violation from sase-209 on origin/master (18e8ebf25c).

[2026-12-19T00:45:39Z · dev-q.3.1.3] Completed Phase 3 (sase-catalog-cli-doctor) on sase origin/master (18e8ebf25c) against sase-core HEAD c362cb168f1a7680762993fbd480ad4c2c3f8ae1. Verified sase-core-revision.txt ratchet, validate_sase_core_rs, ruff format/check, sync_footprint_catalog --check, sync_completion_spec --check, render_docs --check, check_epic_symbol_freshness, sase snippet list/show, sase doctor -C config.retired_ace_snippets -v (WARN config.retired_ace_snippets on retired ~/.config/sase/sase.yml ace.snippets), and empty sase bead epic-symbols dev-q.3.1.3. Governed check (95a62b4920f19b05a51eb486b8c15d99 with env -u GIT_EDITOR) passed all 21 pre-test stages (except 4 known mypy and 10 known sase-209 symvision items) and 67538/67557 tests (20 skipped; 0 Phase 3 failures; 18 KNOWN/witnessed clean-base failures plus 1 clean-base _types.py regression from commit 65fd0273c7 recorded as PROPOSED FOLLOW-UP).

[2026-12-19T01:10:12Z · dev-q.3.1.3] STITCH FAILED: host finalization failed (CalledProcessError) for run 20261218114051 (dev-q.3.1.3); reopening this run's still-current done closes.
Repositories without landing proof: sase (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase; no landing marker).
Preserved commit-message paths: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/.sase/finalizers/commit-message-556330-1797641215693985544.txt.
Failure evidence: ", or "will be notified" message. Use your tools now and complete the task.\n- Put the final user-facing answer directly in stdout.\n\n--- User Prompt ---\nThe built-in SASE commit finalizer hit a merge/rebase conflict while committing repository sase. This is an automated host instruction, not a message from the user.\n\nTarget repository: sase\nTarget checkout path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase\n\nThis is the single conflict-repair turn for this repository during this run. Operate from the checkout holding the paused operation; use an explicit working directory for commands instead of changing the provider process\'s global working directory. Use the existing `/sase_repo` access workflow when it is required for this checkout.\n\nInspect the live unmerged files with the VCS, resolve their semantics, stage the resolved files, and review the staged result before continuing. Verify the integrated content affected by the repair, including relevant automatically merged content; do not choose checks solely from the old dirty file snapshot.\n\nConsult the target repository\'s applicable instructions and locally defined verification commands. Run the checks they require for these changes in the working directory those checks specify. A mandatory all-changes gate remains mandatory, including for JSON or Markdown repairs, and a failing or unavailable required gate is a verification failure, not an absent gate.\n\nConfirm that the selected command definition and working directory belong to the target repository\'s verification procedure. Do not substitute a parent, launch-workspace, or sibling repository\'s gate just because the target has none; account for task runners discovering ancestor configuration. A command outside the repository is appropriate only when applicable instructions explicitly delegate verification there and it actually checks this target content.\n\nIf there is no applicable gate, validate the resolved files directly. For structured data, check parsing plus relevant schema or invariants; for JSON artifact-link indexes, preserve distinct records and counts, detect duplicate identities, and maintain required ordering. For prose, review that intended content from both sides survives. Verify that no unresolved entries or conflict markers remain. Parse success alone is insufficient, but do not invent a full test suite to repair a document.\n\nBriefly report the repository, the checks performed and their results, or why no applicable gate exists and which direct checks were used. Then continue the paused VCS operation and run `sase stitch create --resume`. If continuing reveals further conflicts, repeat the resolution and verification steps.\n\nA clean conflict-marker resolution does not prove the merge is semantically correct. When both sides add an entry to the same list, dict, tuple, or enum, git can merge both entries and leave a duplicate; semantic mistakes need checks that actually cover the merged content.\n\nScope: these restrictions apply only to the paused operation in sase. Do not start a new stitch, skip, abort, or stash it, and do not create a fresh commit in sase to work around the conflict; repair and resume the paused one instead.\n\nThis does not change what you owe elsewhere. Your standing obligation to declare and commit every repository you changed this turn is unaffected: after the resume succeeds, finish the turn through `/sase_final` as usual. If this repository is still dirty after the resume, the declaration\'s commit decision for it will be executed as a single follow-up commit, so the message you declare there is the message that lands. Include any other repository that is still dirty; after this declaration is accepted, the host executes remaining declared repository obligations once in a bounded continuation and will not start another conflict-repair turn.']' returned non-zero exit status 1.
... truncated to last 4000 chars ...
... truncated to last 4000 chars ....
Hook output tail: src/sase/macros/skills/sase_git_commit.md 18ms (unchanged)
src/sase/macros/skills/sase_handoff.md 9ms (unchanged)
src/sase/macros/skills/sase_memory_read.md 13ms (unchanged)
src/sase/macros/skills/sase_memory_write.md 13ms (unchanged)
src/sase/macros/skills/sase_monitor.md 35ms (unchanged)
src/sase/macros/skills/sase_new_task.md 17ms (unchanged)
src/sase/macros/skills/sase_notify.md 8ms (unchanged)
src/sase/macros/skills/sase_patches.md 14ms (unchanged)
src/sase/macros/skills/sase_plan.md 14ms (unchanged)
src/sase/macros/skills/sase_project.md 10ms (unchanged)
src/sase/macros/skills/sase_questions.md 11ms (unchanged)
src/sase/macros/skills/sase_repo.md 8ms (unchanged)
src/sase/macros/skills/sase_run.md 22ms (unchanged)
src/sase/macros/skills/sase_sudo.md 12ms (unchanged)
src/sase/macros/skills/sase_var.md 13ms (unchanged)
src/sase/macros/skills/SKILL.frame.template.md 1ms (unchanged)
src/sase/macros/split_file.md 3ms (unchanged)
src/sase/macros/summarize.md 2ms (unchanged)
src/sase/macros/t.md 1ms (unchanged)
src/sase/macros/tribe.md 1ms (unchanged)
src/sase/memory/assets/memory-directory-map.prompt.md 7ms (unchanged)
src/sase/sdd/assets/agents-directory-map.png.prompt.md 7ms (unchanged)
src/sase/sdd/assets/beads-directory-map.png.prompt.md 5ms (unchanged)
src/sase/sdd/assets/plans-directory-map.png.prompt.md 6ms (unchanged)
src/sase/sdd/assets/research-directory-map.png.prompt.md 4ms (unchanged)
tests/ace/tui/artifacts_contract/fixtures/notes/hello__a.md 2ms (unchanged)
tests/ace/tui/artifacts_contract/fixtures/notes/hello.md 1ms (unchanged)
tests/ace/tui/repro/README.md 4ms (unchanged)
tests/fixtures/agy/README.md 2ms (unchanged)
tests/fixtures/blog_import/essay.md 2ms (unchanged)
tests/fixtures/codex_stream/README.md 3ms (unchanged)
tests/fixtures/macro_named_input_types.md 3ms (unchanged)
tests/fixtures/qwen_stream/README.md 1ms (unchanged)
tests/perf/README.md 20ms (unchanged)
tests/plan_chain_golden/README.md 3ms (unchanged)

---------- Fixing keep-sorted blocks in YAML files... ----------
[stderr]
.venv-format/bin/ruff format src/ tests/
.venv-format/bin/ruff check --fix src/ tests/
.venv-format/bin/python tools/render_docs --format-only
.venv/bin/python tools/render_docs --sase-only
Local commands in /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/sase/sase.yml were skipped (no-acknowledgment); run `sase config trust allow /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase` after review.
node_modules/.bin/prettier --write "**/*.md"
git ls-files -z '*.yml' '*.yaml' | xargs -0 -r sh -c 'for path do [ ! -e "$path" ] || printf "%s\0" "$path"; done' sh | xargs -0 -r .venv-format/bin/keep-sorted
.venv-format/bin/python tools/check_docs --fix
.venv/bin/python tools/sync_footprint_catalog --write
Local commands in /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/sase/sase.yml were skipped (no-acknowledgment); run `sase config trust allow /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase` after review.
.venv/bin/python tools/sync_completion_spec --write
Local commands in /home/bryan

… and 3485 more characters

## Dependencies

- **Depends on:** [dev-q.3.1.2](dev-q.3.1.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.3.1.4](dev-q.3.1.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.3.md) | [dev-q.3.1.3](dev-q.3.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.3--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-q.3.1.4][2] | Need phase 3 landed notes so TUI work builds on the catalog cutover rather than redoing it | 1 |
| read-by | [agent:dev-q.3.1.6.land--code][3] | Recheck the landed parent descendants, notes, resolutions, and post-child drift before completing dev-q.3.1 | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.3.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
