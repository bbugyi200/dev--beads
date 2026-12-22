# Bead: dev-z.4.1.5 — Scaffold bob-sase with a lazy resident sase lsp client and per-fence documents

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.5` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST · **Closed:** 2026-12-20 15:47:25 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:e1145ce0c6c7c43d1ad5f660 | attached via sase artifact create --bead |
| related | file:explicit:e48ea977860b8f3e1043f030 | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

sase-client: Create the bob-sase plugin (fragments build, docs page, settings, mobile-safe loading), a lazy stdio LSP client with bounded restart, and per-fence sase-block:// virtual documents with exact UTF-16 mapping. Register bob-sase in chezmoi plugins.sync and deploy it.

## Notes

[2026-12-20T20:29:50Z · dev-z.4.1.5--1] PROPOSED FOLLOW-UP: Review live vault settings for Bob SASE — bob plugins sync -p bob-sase --repo "$PWD" --no-pull --dry-run warns that .obsidian/plugins/bob-sase/ is not ignored by vault Git and bob-sase is absent from .obsidian/community-plugins.json. Keep managed files out of vault Git and enable the plugin in Obsidian for live use. The scoped deploy does not change those settings.

[2026-12-20T20:45:54Z · dev-z.4.1.5--2] PROPOSED FOLLOW-UP: Update to note 1 after deployment — vault Git now tracks all three managed files under .obsidian/plugins/bob-sase/ (manifest.json, main.js, styles.css). The post-sync report and a fresh bob plugins list agree. Coordinate the ignore rule and any untracking across hosts, since a pull can remove the managed copies elsewhere. Bob SASE remains disabled in Obsidian. Vault settings, notes and Git index were left alone.

[2026-12-20T20:47:25Z · dev-z.4.1.5--2] Delivered Bob SASE 0.1.0 with a lazy stdio language server, bounded restart, mobile fallback, one virtual document per task fence, UTF-16 mappings, settings, docs and v1 API. Confirmed on origin/master in bob-plugins at 2c805d754acc1eb708a3950e7d654e835e785431 and c7bd28b633c538b6dc40e9a50784a21683c255d4 (literal executable-path marker and regenerated bundle, atop integrated 1c65d6c60147a522abb86545e597cb16e641f2c9). Chezmoi allowlist landed at 0deea0d7f9a7f0b1bb3ae6687fc98f7681ed6b5b.

npm run build, npm run build:check, npm run docs:inventory:check, git diff --check, node scripts/validate-manifests.mjs (14/14) and chezmoi just check passed. Monitor pbrjhxr7y899 stopped before deployment on the path marker failure, fixed in c7bd28b6. BOB_SASE_INTEGRATION=1 node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-prose-field-roles.cjs scripts/test-bob-sase.cjs scripts/test-task-fences-twin-copies.cjs scripts/test-plugin-bundle-budgets.cjs passed again on the landed commit (29/29 including real sase lsp). A synthetic sase bob preview and sase lsp route change from dev to sase kept one document with three semantic tokens on each route.

Post-commit monitor fjwa2mczx2s4 exited 0 (file:monitor-retained-log:fjwa2mczx2s4). npm run docs:check passed with 449 tests passed and one font dependency skip. npm test passed with 13,217 unit passes, 9 skips and 53/53 performance passes. Reports and logs under bob-plugins/node_modules/.bob-sase-checks include docs-fixed.log, npm-fixed.log, preview.json, sync.json and list.json.

From bob-plugins with results="$PWD/node_modules/.bob-sase-checks", xvfb-run -a npm run smoke:obsidian -- --report "$results/before-fixed.json" passed (442 ms, file:explicit:e1145ce0c6c7c43d1ad5f660). Ran chezmoi update -a --force, previewed and ran bob plugins sync -p bob-sase --repo "$PWD" --no-pull -f json (3 created). Repeat --dry-run found 0 to copy, 0 skipped, 3 unchanged. xvfb-run -a npm run smoke:obsidian -- --deployed-vault "${BOB_DIR:-$HOME/bob}" --report "$results/after-fixed.json" passed (441 ms, file:explicit:e48ea977860b8f3e1043f030). Both isolated runs loaded bob-sase, had matching managed hashes, 57.8 MiB peak heap, four passing editor cases and zero load errors, exceptions, rejections or crashes. Fresh bob plugins list --repo "$PWD" --no-pull -f json confirmed 14/14 synced and bob-sase clean at c7bd28b6. See notes 1 and 2 for live enablement and vault Git tracking. No forced plugin overwrite or edits to live notes or settings.

sase bead epic-symbols dev-z.4.1.5 returned zero entries. Confirmed the warning reflects the absence of a Justfile both locally and at the current dev origin/main.

## Dependencies

- **Depends on:** [dev-z.4.1.1](dev-z.4.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.6](dev-z.4.1.6.md) ✓ · ⧖ 2026-12-20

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
| read-by | [agent:dev-z.4.1.4--1][2] | Check whether deployment tracking warnings for bob-sase are already noted by the owning phase | 1 |
| read-by | [agent:dev-z.4.1.5--1][3] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.4.1.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][5] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.2.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.4.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.5.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
