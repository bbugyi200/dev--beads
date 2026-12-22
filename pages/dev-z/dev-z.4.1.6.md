# Bead: dev-z.4.1.6 — Highlight sase blocks and show diagnostics and hover

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.6` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST · **Closed:** 2026-12-20 16:16:08 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:8b26dc8229ef05c196d69130 | attached via sase artifact create --bead |
| related | file:explicit:c922187e4cc29640c5e1125c | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

sase-tokens: Turn semantic tokens and the 18-slot project palette into CM6 decorations inside sase fences, add the zero-dependency lexical fallback for mobile or no-sase hosts, and show diagnostics underlines and hover cards within the editor performance budgets.

## Notes

[2026-12-20T21:01:30Z · dev-z.4.1.6] PROPOSED FOLLOW-UP: Expose Jinja delimiters and variables in sase-core semantic tokens — the installed sase lsp and crates/sase_macro_lsp/src/semantic_tokens.rs emit none for {{ bob }} or {% if x %}. Bob SASE fills gaps with lexical spans, giving server spans precedence. Native tokens could also recognize multi-line expressions and literal zones across clients.

[2026-12-20T21:16:08Z · dev-z.4.1.6--1] Verified bob-plugins commit 7b78824ce5b43e2628bbe525c9159893864840bc on origin/master, atop 2d72101f50605773b4e3272ee1cc978eef632441. Bob SASE now highlights task recipe payloads with the server legend and all 18 project accents, maps marks through edits, underlines errors and warnings, and shows docs and signatures via mouse or keyboard. Offline and mobile highlighting uses local rules. Local Jinja spans also fill gaps in the current server response (follow-up in note 1).

Rechecked on the landed commit with BOB_SASE_INTEGRATION=1 node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-bob-sase.cjs scripts/test-bob-sase-performance.cjs scripts/test-plugin-bundle-budgets.cjs scripts/test-task-fences-twin-copies.cjs scripts/test-prose-field-roles.cjs scripts/test-obsidian-startup-smoke.cjs. All 54 passed including real sase lsp. The 2,020-line fixture stayed below 12.5 ms/edit both without a fence and inside a recipe.

Monitor d7bx20f9r5bx exited 0 (file:monitor-retained-log:d7bx20f9r5bx). npm run build, npm run build:check, git diff --check and npm run docs:check passed (449 docs tests passed, one font dependency skip). npm test passed with 13,235 unit passes, 9 skips and 55/55 performance passes. npm run test:e2e:sase passed in real Obsidian with a fake server in Source and Live Preview, both themes, including mouse and keyboard hover, edits, diagnostic clearing and fallback.

From bob-plugins with results="$PWD/node_modules/.bob-sase-tokens-checks", xvfb-run -a npm run smoke:obsidian -- --report "$results/before.json" passed (332 ms, file:explicit:c922187e4cc29640c5e1125c). Previewed and ran bob plugins sync -p bob-sase --repo "$PWD" --no-pull -f json. Only main.js and styles.css were backed up and updated. Repeat --dry-run found 0 to copy, 0 skipped, 3 unchanged. xvfb-run -a npm run smoke:obsidian -- --deployed-vault "${BOB_DIR:-$HOME/bob}" --report "$results/after.json" passed (327 ms, file:explicit:8b26dc8229ef05c196d69130). Both isolated runs had identical managed hashes, 57.9 MiB peak heap, all four editor cases passing and zero exceptions, rejections, load errors or crashes. Verified docs.log, npm.log, sync.json and list.json. bob plugins list --repo "$PWD" --no-pull -f json reported 14/14 synced, zero drift and a clean Bob SASE deployment at 7b78824c.

Live Bob SASE remains disabled and vault Git still tracks its three files, as recorded on dev-z.4.1.5 note 2. No force, vault note, settings or Git index changes. sase bead epic-symbols dev-z.4.1.6 returned no entries. Confirmed dev has no Justfile locally or at origin/main.

## Dependencies

- **Depends on:** [dev-z.4.1.5](dev-z.4.1.5.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.7](dev-z.4.1.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.6.md) | [dev-z.4.1.6](dev-z.4.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
