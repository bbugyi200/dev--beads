# Bead: dev-q.9 — Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.9` · **Size:** medium
**Created:** 2026-12-18 09:48:43 EST · **Closed:** 2026-12-19 07:38:32 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

rollout-finish: cumulative final gate refreshing installed snipstop to the neovim-cutover SHA, applying the verified chezmoi patch artifact (LuaSnip load_standalone, _snip_utils.lua prune, 5-shim deletion) plus any deferred Mac or sase.yml sweep, and executing the cross-host create/edit/scope/delete acceptance proof.

## Notes

[2026-12-19T12:34:46Z · dev-q.9] PROPOSED FOLLOW-UP: Finish Go live 3 carry on Mac (keychain-blocked): run ./Scripts/install.sh --check-signing from a GUI-unlocked session, then sign+install Bob Mac Capture and verify signpost latency budgets. Checkout is now 2571e66 (contains tested f81cf855 plus 4 newer record-card/rules commits); installer must verify the installed commit. swift test over ssh fails with no XCTest module (toolchain env) and install is refused while the login keychain is locked — both environmental, unchanged since dev-q.8.

[2026-12-19T12:38:32Z · dev-q.9] Go live 4 verified. (1) snipstop refreshed to corrected neovim-cutover revision be532a5014c0695aa67bd875ac73cee590590ccc (tree 4c38ef92, exporter blob 880e889f; numeric-repeat smoke $1${1:2} $2! -> ${1}2 $2! green) installed on athena, apollo, mac via cargo install --locked --force, replacing 021c9fcc everywhere. (2) Verified chezmoi patch file:explicit:d14b6ea794ba2ce8bdaa8e55 applied clean via git am --3way onto 80179a98 in linked chezmoi (LuaSnip load_standalone config.snipstop, _snip_utils prune of 30 entries, run_onchange export hook, 5-shim deletion via .chezmoiremove, busted+bashunit tests); full just check green (fmt, luacheck 0 warn/182, prettier, busted nvim 14/2-pending, hammerspoon 720, bashunit 792/4057 assertions, pytest 26). Commit declared via finalizer; post-stitch chezmoi update on each host deploys it. (3) Deferred dev-q.7 post-landing executed: chezmoi update -a --force on athena/apollo/mac to 80179a98; deployed YAML matches manifest (snippets 86745716, retired sase.yml 9b483732, no ace.snippets key, prs/compare kept). (4) Deferred mac wheel fixed: just install-dev -y on mac rebuilt sase_core_rs (maturin 363s); sase snippet list works (131 snippets), mac parity 259+prs=261. (5) Capture install still keychain-blocked over ssh (same as dev-q.8; checkout now 2571e66 containing tested f81cf855); recorded as PROPOSED FOLLOW-UP with install-target note; swift test unavailable over ssh (no XCTest module) — both environmental. (6) Content review: confirmed Lua-vs-shared divergence shape (e.g. Lua di multi-stop defaults vs shared di bare body; Lua CLs default vs shared gta bare stop); shared catalog authoritative, no seed edits (hash unchanged), no task filed, per routing. (7) Acceptance proof: full create/expand/edit/scope/delete probe lifecycle green on all 3 hosts (scope isolation: global rm makes trigger unresolvable while sase-scope copy expands); all catalogs byte-identical after (86745716, sources clean); apollo apply-failure path verified loud (exit 2, explicit chezmoi-apply error, no silent state). (8) Live export via manifest command: 109 entries, cb/cbb/h excluded; headless nvim 0.13 + LuaSnip load_standalone: 218 markdown snippets, 0 in python. Parity 261 (259+2) on all hosts; snipstop check --scope sase and --profile capture ok. Post-stitch: run chezmoi update -a --force per host to deploy the patch (export hook + shim removal), then spot-check ~/.cache/nvim/snipstop/snippets.code-snippets regeneration.

## Dependencies

- **Depends on:** [dev-q.5](dev-q.5.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.6](dev-q.6.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.7](dev-q.7.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.8](dev-q.8.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.9/README.md) | [dev-q.9](dev-q.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@aa360db`](https://github.com/bbugyi200/dotfiles/commit/aa360db323c5d617f083ee09c11fa1bac9cae759) | feat(nvim): cut LuaSnip over to Snipstop VS Code export and retire SASE shims | [dev-q.9](dev-q.9.md) | 2026-12-19 07:39:53 EST |
