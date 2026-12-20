# Bead: dev-z.4.1.5 — Scaffold bob-sase with a lazy resident sase lsp client and per-fence documents

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.5` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:e1145ce0c6c7c43d1ad5f660 | attached via sase artifact create --bead |
| related | file:explicit:e48ea977860b8f3e1043f030 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

sase-client: Create the bob-sase plugin (fragments build, docs page, settings, mobile-safe loading), a lazy stdio LSP client with bounded restart, and per-fence sase-block:// virtual documents with exact UTF-16 mapping. Register bob-sase in chezmoi plugins.sync and deploy it.

## Notes

[2026-12-20T20:29:50Z · dev-z.4.1.5--1] PROPOSED FOLLOW-UP: Review live vault settings for Bob SASE — bob plugins sync -p bob-sase --repo "$PWD" --no-pull --dry-run warns that .obsidian/plugins/bob-sase/ is not ignored by vault Git and bob-sase is absent from .obsidian/community-plugins.json. Keep managed files out of vault Git and enable the plugin in Obsidian for live use. The scoped deploy does not change those settings.

[2026-12-20T20:45:54Z · dev-z.4.1.5--2] PROPOSED FOLLOW-UP: Update to note 1 after deployment — vault Git now tracks all three managed files under .obsidian/plugins/bob-sase/ (manifest.json, main.js, styles.css). The post-sync report and a fresh bob plugins list agree. Coordinate the ignore rule and any untracking across hosts, since a pull can remove the managed copies elsewhere. Bob SASE remains disabled in Obsidian. Vault settings, notes and Git index were left alone.

## Dependencies

- **Depends on:** [dev-z.4.1.1](dev-z.4.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.6](dev-z.4.1.6.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.5.md) | [dev-z.4.1.5](dev-z.4.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.2--1][1] | Check whether bob-sase is awaiting its separate deployment, since the integrated smoke checks all plugins | 1 |
| read-by | [agent:dev-z.4.1.5--1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.2.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.5.md

<!-- sase:referenced-by:end -->
