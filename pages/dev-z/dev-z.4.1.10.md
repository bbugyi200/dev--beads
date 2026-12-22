# Bead: dev-z.4.1.10 — Expand sase-scope Snipstop snippets inside sase blocks

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.10` · **Size:** medium
**Created:** 2026-12-20 14:19:13 EST · **Closed:** 2026-12-20 17:27:04 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

snippets-sase: Lift bob-snippets code vetoes only inside direct-child sase payloads, load a cached --scope sase snapshot there with #{project} bound from the leading +project or bob-sase, yield Tab to the sase completion popover, and fix forw in chezmoi so all 17 sase snippets expand.

## Notes

[2026-12-20T22:23:30Z · dev-z.4.1.10--1] PROPOSED FOLLOW-UP: Investigate intermittent bob-plugins api.taskLinks typed keystroke p95 failures — scripts/test-block-id-prompt-task-links-api-performance.cjs:155 exceeded 12 ms at 22.9 ms in npm test (monitor a3w5exb96pm1) and 21.07 ms on the first npm run test:perf retry. On unchanged 8f080785 the isolated file passed at 6.32 ms and all 55 perf tests passed on retry at 7.11 ms. Clean 17a5458d passed isolated at 7.16 ms and in the suite at 7.79 ms. No benchmark or block-id-prompt changes and no matching task found.

[2026-12-20T22:27:04Z · dev-z.4.1.10--1] Landed bob-plugins 8f080785c7cced5f6aa04790cbb64467975463bf and chezmoi 35e962f7d3fe06d55713b971f49e71045592de71. Tab and picker use the SASE catalog only inside direct-child recipe payloads, with project binding, UTF-16 offsets, unbound guards and completion priority. Fixed forw. Snipstop check, both strict scopes and chezmoi just check passed. Applied chezmoi update -a --force and verified all 17 live Tab triggers match source and are absent from the obsidian scope. npm run build:check and docs:check passed. npm test passed 13,244 unit tests (9 skips) but hit one intermittent taskLinks timing failure. npm run test:perf passed 55/55 unchanged on retry, see follow-up. Focused tests passed 98/98. npm run test:e2e:snippets passed all 428 real Obsidian assertions including recipe scope in Source/Live Preview with Vim on/off. Pre-sync smoke passed. bob plugins sync --repo "$PWD" --no-pull -p bob-snippets updated only main.js. Final dry run showed 3 unchanged, 0 copied/skipped. Verified against landed 85d9bf18 after concurrent plugin deployments, with identical bob-snippets, 132/132 focused tests including real sase lsp, 428/428 E2E, deployed-vault startup smoke pass and 14/14 synced. bob-snippets enabled, bob-sase remains disabled so explicit +project is available for project snippets. No vault notes, tracking or enablement changed. No epic symbols, Justfile absent locally and on origin/main.

## Dependencies

- **Depends on:** [dev-z.4.1.7](dev-z.4.1.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.10](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.10.md) | [dev-z.4.1.10](dev-z.4.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@35e962f`](https://github.com/bbugyi200/dotfiles/commit/35e962f7d3fe06d55713b971f49e71045592de71) | fix(snipstop): correct forw and enable Tab for all 17 sase triggers | [dev-z.4.1.10](dev-z.4.1.10.md) | 2026-12-20 17:03:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
