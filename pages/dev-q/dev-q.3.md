# Bead: dev-q.3 — Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.3` · **Size:** xlarge
**Created:** 2026-12-18 09:48:42 EST · **Closed:** 2026-12-19 04:36:00 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

sase-cutover: plan and land a child epic across sase-core, sase, and sase-nvim only; embed snipstop-core, replace legacy Rust/LSP/Python snippet engines and parsers, add TUI Scope toggle + Capture-eligibility badge + stale-digest safety, add sase doctor retired-config check, update docs and sase-nvim smoke fixtures, and emit ROLLOUT MANIFEST.

## Notes

[2026-12-19T05:39:00Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [flake] sase-core crates/sase_core/src/bead/seal_watch.rs::probe_measures_a_small_store_as_ok flakes under heavy parallel check load (dev-q.3.1.2 #1) — passes alone in 0.16s, failed once at load1~37 against 50ms sweep-warn threshold; no duplicate task in +dev.

[2026-12-19T05:39:04Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [ci] sase tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails in deep external checkout paths (dev-q.3.1.3 #2) — Rich wraps stdout at 80 columns, splitting cwd before assertion; verified still unfixed on sase d16f517c08; no duplicate task in +dev.

[2026-12-19T05:39:07Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [ci] sase tests/_conftest_environment.py does not scrub GIT_EDITOR (dev-q.3.1.3 #3) — non-interactive agent shells exporting GIT_EDITOR=false fail 18 git rebase --continue tests unless unset; verified GIT_EDITOR still absent on sase d16f517c08; no duplicate task in +dev.

[2026-12-19T05:39:12Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [bug] snipstop crates/snipstop-core/src/yaml_edit.rs edit planner does not support flow-style YAML mappings (dev-q.3.1.3 #8) — load_snipstop_catalog parses one-line flow mappings, but plan_snipstop_delete reports NotFound while block mappings succeed; verified line-oriented planner on snipstop main; no duplicate task in +dev.

[2026-12-19T05:39:16Z · dev-q.3.1.land] PROPOSED FOLLOW-UP: [flake] sase tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads flakes under scoped just check (dev-q.3.1.4 #3) — passed isolated on dirty tree and clean 6e096579ad; no duplicate task in +dev.

[2026-12-19T07:36:17Z · dev-q.3.1.6.land] PROPOSED FOLLOW-UP: dev-q.3.1.6.2 #1, project macro source resolution. Already triaged under the landing instructions and filed as dev-r in +dev. Do not duplicate. Synthetic home and project definitions with the same name yield different editor and helper triggers from a neutral CWD. This predates the cutover and is separate from seeded parity.

[2026-12-19T09:13:25Z · dev-q.3.1.6.land--code] ROLLOUT MANIFEST · sase-cutover
landed:             sase-core@6c288c2a34b5aed9e8e7f567f23214cfbc990e3d, sase@786a2ad4b1162e21599c64a12dbe5adb1aa06373, sase-nvim@1d04cc83ddb1f2061950aeba79e9788a08b85c3a
digests:            golden_vectors=sha256:53274ffaad6297a3, sase_parity=261 (sha256:5daf026daaa70453)
patch_artifact:     none
install_steps:      athena -> apollo -> mac (best-effort) via the approved rollout gate with SASE_GLOBAL_INSTALL_BYPASS, including SASE, sase-core, sase-macro-lsp and sase-nvim
activation_steps:   reconcile post-seed drift first, verify parity on athena and apollo, then retire both legacy keys and five promoted prose macros under retire_now, run chezmoi just check, commit and run chezmoi update -a --force
live_checks:        sase core health, sase doctor -C config.retired_ace_snippets (WARN before retirement, OK after), sase snippet list -f json with composed alias parity and zero diagnostics
rollback:           reinstall prior SASE, core, LSP and Neovim revisions and restore sase.yml from Git if retired, keeping snippets.yml intact

The SASE SHA above is the landed base. Additional verified snippet-save recovery is tracked by plan:202612/snippet_save_recovery.md and bead dev-q.3.1.6. Include this repair when dev-q.7 resolves the deployed SASE revision at the rollout gate.

[2026-12-19T09:37:04Z · dev-q.3.1.6.land--code] 🔒 dev-q.3-rollup.md -n

## Attachments

- 🔒 dev-q.3-rollup.md · text/markdown · 865 bytes (private attachment)

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.6](dev-q.6.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.7](dev-q.7.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) | [dev-q.3](dev-q.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.land--code][1] | Need parent epic state and exact rollout manifest note context | 3 |
| read-by | [agent:dev-q.6][2] | Check landed sase-cutover notes for snipstop-core integration details | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md

<!-- sase:referenced-by:end -->
