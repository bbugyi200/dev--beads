# Bead: dev-z.4.1.5 — Scaffold bob-sase with a lazy resident sase lsp client and per-fence documents

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.5` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

sase-client: Create the bob-sase plugin (fragments build, docs page, settings, mobile-safe loading), a lazy stdio LSP client with bounded restart, and per-fence sase-block:// virtual documents with exact UTF-16 mapping. Register bob-sase in chezmoi plugins.sync and deploy it.

## Notes

[2026-12-20T20:29:50Z · dev-z.4.1.5--1] PROPOSED FOLLOW-UP: Review live vault settings for Bob SASE — bob plugins sync -p bob-sase --repo "$PWD" --no-pull --dry-run warns that .obsidian/plugins/bob-sase/ is not ignored by vault Git and bob-sase is absent from .obsidian/community-plugins.json. Keep managed files out of vault Git and enable the plugin in Obsidian for live use. The scoped deploy does not change those settings.

## Dependencies

- **Depends on:** [dev-z.4.1.1](dev-z.4.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.6](dev-z.4.1.6.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.5.md) | [dev-z.4.1.5](dev-z.4.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0deea0d`](https://github.com/bbugyi200/dotfiles/commit/0deea0d7f9a7f0b1bb3ae6687fc98f7681ed6b5b) | feat(bob): include bob-sase in plugin sync | [dev-z.4.1.5](dev-z.4.1.5.md) | 2026-12-20 15:12:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.2--1][1] | Check whether bob-sase is awaiting its separate deployment, since the integrated smoke checks all plugins | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.2.md

<!-- sase:referenced-by:end -->
