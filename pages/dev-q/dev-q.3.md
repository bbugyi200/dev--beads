# Bead: dev-q.3 — Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.3` · **Size:** xlarge
**Created:** 2026-12-18 09:48:42 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

sase-cutover: plan and land a child epic across sase-core, sase, and sase-nvim only; embed snipstop-core, replace legacy Rust/LSP/Python snippet engines and parsers, add TUI Scope toggle + Capture-eligibility badge + stale-digest safety, add sase doctor retired-config check, update docs and sase-nvim smoke fixtures, and emit ROLLOUT MANIFEST.

## Notes

[2026-12-19T05:39:00Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [flake] sase-core crates/sase_core/src/bead/seal_watch.rs::probe_measures_a_small_store_as_ok flakes under heavy parallel check load (dev-q.3.1.2 #1) — passes alone in 0.16s, failed once at load1~37 against 50ms sweep-warn threshold; no duplicate task in +dev.

[2026-12-19T05:39:04Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [ci] sase tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails in deep external checkout paths (dev-q.3.1.3 #2) — Rich wraps stdout at 80 columns, splitting cwd before assertion; verified still unfixed on sase d16f517c08; no duplicate task in +dev.

[2026-12-19T05:39:07Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [ci] sase tests/_conftest_environment.py does not scrub GIT_EDITOR (dev-q.3.1.3 #3) — non-interactive agent shells exporting GIT_EDITOR=false fail 18 git rebase --continue tests unless unset; verified GIT_EDITOR still absent on sase d16f517c08; no duplicate task in +dev.

[2026-12-19T05:39:12Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [bug] snipstop crates/snipstop-core/src/yaml_edit.rs edit planner does not support flow-style YAML mappings (dev-q.3.1.3 #8) — load_snipstop_catalog parses one-line flow mappings, but plan_snipstop_delete reports NotFound while block mappings succeed; verified line-oriented planner on snipstop main; no duplicate task in +dev.

[2026-12-19T05:39:16Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [flake] sase tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads flakes under scoped just check (dev-q.3.1.4 #3) — passed isolated on dirty tree and clean 6e096579ad; no duplicate task in +dev.

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.6](dev-q.6.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [dev-q.7](dev-q.7.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) | [dev-q.3](dev-q.3.md) | 0 |
