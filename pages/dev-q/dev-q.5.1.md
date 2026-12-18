# Bead: dev-q.5.1 — Upgrade Snipstop VS Code Export and Prepare Neovim LuaSnip Cutover

[Bead Pages](../README.md) / [dev-q.5](dev-q.5.md) / dev-q.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) · **Assignee:** `dev-q.5.1.land`
**Created:** 2026-12-18 11:35:17 EST · **Closed:** 2026-12-18 13:24:56 EST
**Plan:** [202612/neovim\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/neovim_cutover.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:d14b6ea794ba2ce8bdaa8e55 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md

<!-- sase:links:end -->

## Description

bbugyi200/snipstop exports scoped, suffix-safe, single-visit VS Code snippets atomically, and an immutable git format-patch artifact proven in headless Neovim cuts LuaSnip over to snippets.yml, retires the 5 legacy chezmoi SASE mirror shims, and hands ROLLOUT MANIFEST · neovim-cutover to dev-q.9 without mutating live chezmoi or host installs.

## Notes

[2026-12-18T18:06:39Z · dev-q.5.1.land] Landing review and follow-up triage. Read all 3 done phases and all 5 notes, no NO COMMIT entries. dev-q.5.1.1 landed 6b92c8189ffa099d8481d1f0fb51da36254cb959 directly on 021c9fcc. No later dev or Snipstop drift. Phases .2/.3 correctly required only a scratch patch and proof. Reapplied file:explicit:13527bd5a12da2e624e20801 (sha256 abeaeb9424ec6a9fbb0786e35c7973ef213cd8dcdbfed988bee262787d366daa) over 0411adbb seed + 5281141a macro. Regenerated catalog matches seed except chezmoi setting. Verified 29 global + 1 scoped removed, 31 retained, 3 excluded, 218 unique export prefixes and zero editor collisions. Snipstop just check passed (121 tests), patched scratch just check passed (14 Neovim, 2 existing pending, 720 Hammerspoon, 770 Bash, 26 Python). Independently filled the .3 proof gap with headless 0.13 in disposable HOME: 4 scopes, 3 code filetypes clear, single editable stop for separated repeats, consecutive atomic replacements through empty {} with no LuaSnip/cmp ghosts, visual wraps, fence, 5 autos, silent missing config/binary, mock + live sase-macro-lsp with 1 demo result, no prompt duplicate, and isolated chezmoi apply of actual hook and removal list removed 5 shims and generated cache. No live changes. Sole proposal dev-q.5.1.2 #1 (6 historic differences: 1 bare replacement, 1 changed stop layout, 4 further body differences) rolled up to dev-q.5 and attached as DISCOVERED ISSUE to active dev-q after /sase_new_task checks. No duplicate, no separate task because dev-q.9 activation retires those Lua definitions and exposes the differences. Pinned converter integration noted on dev-q.3.1. No epic symbols for dev-q.5.1 or dev-q.5.

[2026-12-18T18:06:43Z · dev-q.5.1.land] Landing remains open for a repair tale. In 6b92c818 to_vscode_snippet_body, flattening $1${1:2} $2! produces $12 $2! and real LuaSnip loses the literal 2 versus planner text “2 !”. $1$1${1:2026} and $0${0:5} likewise lose digits. Bracing the preceding bare output tabstop in these cases restored all three in LuaSnip. Also remove the copied single-letter catalog exclusion from the two Bash expected-argv fixtures in the scratch patch to honor synthetic-test hygiene while checking exact parity with the Lua exclusion list. Publish the final rollout manifest only with verified corrections. Never install or apply live here.

[2026-12-18T18:24:56Z · dev-q.5.1.land--code] Landed dev-q.5.1 with numeric-repeat exporter fix and synthetic hook parity patch:
- Snipstop fix (descendant of 6b92c8189ffa099d8481d1f0fb51da36254cb959; same-turn tested tree 4c38ef92af1f6e8b63b04132cf1f859a6851118b, crates/snipstop-core/src/export.rs blob 880e889fac2010021bb7202030e97d18a3a46785; host finalizer commits after turn end): deferred bare $N emission in to_vscode_snippet_body so adjacent digits from flattened repeats brace as ${N} (e.g. $1${1:2} $2! -> ${1}2 $2!, $1$1${1:2026} -> ${1}2026, $0${0:5} -> ${0}5), preserving empty repeats, cross-index repeats, multi-digit indices, empty defaults, real $12 stops, escaping, and plan_rich_snippet_expansion parity. Snipstop `just check` green (fmt, clippy, 124 tests [2+19+90+6+7] across snipstop/snipstop-core/cli/config_io_export/golden_vectors, docs-check, cargo deny).
- Chezmoi patch replacement: file:explicit:d14b6ea794ba2ce8bdaa8e55 (sha256:95afa096be82c15c400eb4cc1574f4ab959baf674212bde3e535f12d0034fb5b) supersedes file:explicit:13527bd5a12da2e624e20801; applied cleanly with git am --3way over chezmoi base 5281141a3164b71c291f61332bca14983098682c. Updated tests/bash/snipstop_nvim_export_hook_test.sh to read EXPORT_EXCLUDES via plain Lua dofile of home/dot_config/nvim/lua/config/snipstop.lua, verifying 3-element shape (cb, cbb, single-letter 3rd) without personal trigger strings in fixtures. Second fresh clone `just check </dev/null` green (fmt-check, keep-sorted, ruff, mypy, llscheck, luacheck 0 warnings/182 files, prettier, nvim busted 14 passed/2 existing pending, hammerspoon busted 720 passed, bashunit 770 passed/3990 assertions, pytest 26 passed).
- 7 headless Neovim 0.13 + LuaSnip + cmp_luasnip + live sase-macro-lsp + isolated chezmoi apply proofs all green: (1) numeric repeat table & separated rep_stop expansion/jump order, 4 prose scopes, sase_only absent; (2) 0 leakage in python/rust/lua; (3) 3 atomic reloads (v1->v2->v3) + {} clear with 0 LuaSnip/cmp ghosts/dupes; (4) cb/cbb visual wrap, -- priority 1001 fence, 5 autosnippets; (5) silent missing binary/config; (6) mock + live sase-macro-lsp filtering (1 demo LSP item, 0 duplicates) + ordinary notes.md intact; (7) minimal isolated chezmoi apply removes all 5 legacy ~/.config/sase/*.md shims and writes ~/.cache/nvim/snipstop/snippets.code-snippets. Live chezmoi, sase-nvim, and +dev clean.
- Triage & manifest: Rollout manifest (ROLLOUT MANIFEST · neovim-cutover) posted on dev-q.5 (includes golden_vectors=sha256:53274ffaad6297a3, chezmoi_base=5281141a3164b71c291f61332bca14983098682c, tested tree/blob, replacement ref, and explicit warning that 6b92c818 alone is insufficient). Sole proposal dev-q.5.1.2 #1 (6 historic Lua/SASE differences) remains rolled up to dev-q.5 and DISCOVERED ISSUE on dev-q with no independent task; LSP pin evidence remains on dev-q.3.1. No epic symbols.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md) | [dev-q.5.1](dev-q.5.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@9566715`](https://github.com/bbugyi200/dev--plans/commit/956671564eb371b86514a8aaf5bfc50129dc94f8) | chore(plans): mark neovim\_cutover plan done | [dev-q.5.1](dev-q.5.1.md) | 2026-12-18 13:27:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.5.1.1][1] | Need parent epic DECISIONS and phase list | 2 |
| read-by | [agent:dev-q.5.1.land--code][2] | Review landing evidence | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md

<!-- sase:referenced-by:end -->
