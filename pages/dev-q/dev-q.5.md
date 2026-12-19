# Bead: dev-q.5 — Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.5` · **Size:** xlarge
**Created:** 2026-12-18 09:48:43 EST · **Closed:** 2026-12-18 13:24:56 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

neovim-cutover: plan and land a child epic upgrading snipstop export --format vscode (--vscode-scope, --exclude, default suffix omission, single-visit repeated stops, atomic --output), verifying LuaSnip load_standalone + _snip_utils.lua prune (keeping cb/cbb visual wrap and --) + 5-shim deletion in a scratch chezmoi clone, registering a git format-patch artifact, and emitting ROLLOUT MANIFEST.

## Notes

[2026-12-18T18:05:44Z · dev-q.5.1.land] PROPOSED FOLLOW-UP: Reconcile pruned LuaSnip placeholder defaults and divergent prose bodies (dev-q.5.1.2 #1). The proposal reported 2 of 30 with Lua-only defaults and 4 other divergent bodies. Comparing the 30 removed LuaSnip node sequences with the seeded and freshly migrated catalogs confirms 6 differences. One has a bare stop in place of its Lua default, one has a different stop layout with two Lua defaults missing, and four have other body differences. Routed to the active dev-q rollout for review before dev-q.9, with no independent task or automatic content edits.

[2026-12-18T18:24:35Z · dev-q.5.1.land--code] ROLLOUT MANIFEST · neovim-cutover
landed:             snipstop@6b92c8189ffa099d8481d1f0fb51da36254cb959 (INSUFFICIENT ALONE without same-turn numeric-repeat fix: tested tree=4c38ef92af1f6e8b63b04132cf1f859a6851118b, crates/snipstop-core/src/export.rs=880e889fac2010021bb7202030e97d18a3a46785; host finalizer commits after turn end)
digests:            golden_vectors=sha256:53274ffaad6297a3, chezmoi_base=5281141a3164b71c291f61332bca14983098682c, patch=sha256:95afa096be82c15c400eb4cc1574f4ab959baf674212bde3e535f12d0034fb5b, snipstop_tree=4c38ef92af1f6e8b63b04132cf1f859a6851118b, snipstop_exporter_blob=880e889fac2010021bb7202030e97d18a3a46785
patch_artifact:     file:explicit:d14b6ea794ba2ce8bdaa8e55 (supersedes file:explicit:13527bd5a12da2e624e20801)
install_steps:      WARNING: snipstop@6b92c8189ffa099d8481d1f0fb51da36254cb959 alone is insufficient and loses digits adjacent to flattened bare stops. Resolve the matching descendant on origin/main via `git log --format='%H %T' 6b92c818..origin/main` matching tree 4c38ef92af1f6e8b63b04132cf1f859a6851118b and check `git rev-parse <candidate>:crates/snipstop-core/src/export.rs` equals 880e889fac2010021bb7202030e97d18a3a46785 (if newer changes alter the tree, verify the exporter blob 880e889fac2010021bb7202030e97d18a3a46785 and rerun the numeric repeat smoke test for $1${1:2} $2!, $1$1${1:2026}, $0${0:5}). Record the full 40-char resolved revision at rollout and install that exact corrected revision on athena, apollo, and best-effort mac (GitHub Release tarball or `cargo install --git https://github.com/bbugyi200/snipstop --rev <resolved_rev> snipstop --locked` with SASE_GLOBAL_INSTALL_BYPASS).
activation_steps:   in chezmoi run `git am --3way "$(sase artifact path file:explicit:d14b6ea794ba2ce8bdaa8e55)"`, run `just check`, commit chezmoi, and run `chezmoi update -a --force` (generates ~/.cache/nvim/snipstop/snippets.code-snippets via run_onchange_after_export_snipstop_nvim.sh.tmpl and removes all 5 ~/.config/sase/*.md shims via .chezmoiremove)
live_checks:        `snipstop export --format vscode --vscode-scope markdown,codecompanion,bugged,yaml --exclude "$(lua -e 'io.write(table.concat(dofile("home/dot_config/nvim/lua/config/snipstop.lua").EXPORT_EXCLUDES, ","))')" --output ~/.cache/nvim/snipstop/snippets.code-snippets` exits 0; headless Neovim proves scoped loading in markdown/codecompanion/bugged/yaml, single-visit numeric-repeat preservation (${1}2 $2!, ${1}2026, ${0}5), 0 leakage in python/rust/lua, cb/cbb visual wrap + -- (---/---) intact, 0 duplicates with sase-macro-lsp in sase_prompt_*.md, and all 5 ~/.config/sase/*.md absent; cross-host __snipstop_probe lifecycle proof green
rollback:           git revert the single chezmoi commit and run `chezmoi update -a --force`; `rm -f ~/.cache/nvim/snipstop/snippets.code-snippets`

[2026-12-18T18:25:44Z · dev-q.5.1.land--code] Phase dev-q.5 verified and closed (child dev-q.5.1 closed done; dev-q remains open for umbrella landing):
- Verified base snipstop@6b92c8189ffa099d8481d1f0fb51da36254cb959 (insufficient alone) + corrected same-turn content identity: tree=4c38ef92af1f6e8b63b04132cf1f859a6851118b, crates/snipstop-core/src/export.rs=880e889fac2010021bb7202030e97d18a3a46785; snipstop `just check` green (124 tests, fmt, clippy, docs-check, cargo deny).
- Replacement chezmoi patch: file:explicit:d14b6ea794ba2ce8bdaa8e55 (sha256:95afa096be82c15c400eb4cc1574f4ab959baf674212bde3e535f12d0034fb5b, chezmoi_base=5281141a3164b71c291f61332bca14983098682c), supersedes file:explicit:13527bd5a12da2e624e20801; scratch `just check </dev/null` green (fmt-check, keep-sorted, ruff, mypy, llscheck, luacheck 0 warnings/182 files, prettier, nvim 14/2 pending, hammerspoon 720, bashunit 770/3990 assertions, pytest 26).
- Proof verdicts: all 7 headless Neovim 0.13 + LuaSnip + cmp_luasnip + live sase-macro-lsp + minimal isolated chezmoi apply (5-shim removal + scoped export cache) proofs green; golden_vectors=sha256:53274ffaad6297a3; plan:202612/neovim_cutover.md marked status: done; ROLLOUT MANIFEST · neovim-cutover posted above (#2).

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.6](dev-q.6.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.9](dev-q.9.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) | [dev-q.5](dev-q.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.5.1.1][1] | Need parent phase DECISIONS for neovim-cutover | 1 |
| read-by | [agent:dev-q.5.1.land--code][2] | Verify the parent phase and manifest | 2 |
| read-by | [agent:dev-q.6][3] | Need ROLLOUT MANIFEST for updated snipstop SHA and VS Code export details | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md

<!-- sase:referenced-by:end -->
