# Bead: dev-q.5 — Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.5` · **Size:** xlarge
**Created:** 2026-12-18 09:48:43 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

neovim-cutover: plan and land a child epic upgrading snipstop export --format vscode (--vscode-scope, --exclude, default suffix omission, single-visit repeated stops, atomic --output), verifying LuaSnip load_standalone + _snip_utils.lua prune (keeping cb/cbb visual wrap and --) + 5-shim deletion in a scratch chezmoi clone, registering a git format-patch artifact, and emitting ROLLOUT MANIFEST.

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.6](dev-q.6.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [dev-q.9](dev-q.9.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) | [dev-q.5](dev-q.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.5.1.1][1] | Need parent phase DECISIONS for neovim-cutover | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.1/README.md

<!-- sase:referenced-by:end -->
