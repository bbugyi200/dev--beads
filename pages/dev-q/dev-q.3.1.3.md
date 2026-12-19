# Bead: dev-q.3.1.3 — Cut over sase Python catalog, session, CLI, and sase doctor

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.3` · **Size:** medium
**Created:** 2026-12-18 11:39:40 EST · **Closed:** 2026-12-18 19:45:39 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Description

sase-catalog-cli-doctor: ratchet sase-core-revision.txt, update validate_sase_core_rs, delete snippet_config_yaml.py and duplicate Python parsers, rewire snippet catalog/mutation/session/watcher/prompt-bar expansion onto snipstop-core, add --scope to sase snippet CLI, remove ace.snippets and ace.snippet_config_path defaults/schema, add checks_config_retired.py check, and pass sase tool run check.

## Notes

[2026-12-19T00:45:20Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Fix clean-base _pending_space_prefill regression in invalidate_prompt_session — commit 65fd0273c7 (sase-209.3) inserted cancel_relaunch_hold_preparations() directly above the _pending_space_prefill = None block in src/sase/ace/tui/actions/agent_workflow/_types.py, breaking tests/ace/tui/test_space_prefill.py::test_late_prefill_dropped_after_dismissal on origin/master (18e8ebf25c).

[2026-12-19T00:45:25Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Fix clean-base Rich column-80 wrap in test_publication_without_target_warns_but_keeps_primary_successful — deep checkout paths wrap in stdout (externa l/projects/sase) and miss the cwd string assertion in tests/test_commit_workflow_publication_outcomes.py.

[2026-12-19T00:45:30Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Scrub GIT_EDITOR in tests/_conftest_environment.py — non-interactive agent shells export GIT_EDITOR=false, causing 18 clean-base git rebase --continue test failures unless unset (env -u GIT_EDITOR passes all 18).

[2026-12-19T00:45:34Z · dev-q.3.1.3] PROPOSED FOLLOW-UP: Split src/sase/bead/relaunch_hold.py (1192 lines vs 1000-line toobig limit) — pre-existing toobig violation from sase-209 on origin/master (18e8ebf25c).

[2026-12-19T00:45:39Z · dev-q.3.1.3] Completed Phase 3 (sase-catalog-cli-doctor) on sase origin/master (18e8ebf25c) against sase-core HEAD c362cb168f1a7680762993fbd480ad4c2c3f8ae1. Verified sase-core-revision.txt ratchet, validate_sase_core_rs, ruff format/check, sync_footprint_catalog --check, sync_completion_spec --check, render_docs --check, check_epic_symbol_freshness, sase snippet list/show, sase doctor -C config.retired_ace_snippets -v (WARN config.retired_ace_snippets on retired ~/.config/sase/sase.yml ace.snippets), and empty sase bead epic-symbols dev-q.3.1.3. Governed check (95a62b4920f19b05a51eb486b8c15d99 with env -u GIT_EDITOR) passed all 21 pre-test stages (except 4 known mypy and 10 known sase-209 symvision items) and 67538/67557 tests (20 skipped; 0 Phase 3 failures; 18 KNOWN/witnessed clean-base failures plus 1 clean-base _types.py regression from commit 65fd0273c7 recorded as PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [dev-q.3.1.2](dev-q.3.1.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.3.1.4](dev-q.3.1.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.3/README.md) | [dev-q.3.1.3](dev-q.3.1.3.md) | 0 |
