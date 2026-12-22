# Bead: dev-z.4.1.9 — Edit and preset task recipes from Task Card Delegate

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.9` · **Size:** medium
**Created:** 2026-12-20 14:19:13 EST · **Closed:** 2026-12-20 15:59:50 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

task-card-sase: Add Edit sase block to Task Card Delegate, implement the delegate_presets choice with one undoable transaction and an explicit merge preview that never clobbers authored recipe text, show the current recipe in Delegate, and keep g toggling #agent in Task Card Tags.

## Notes

[2026-12-20T20:44:35Z · dev-z.4.1.9] Implemented block_recipes in bob-plugins. Delegate d → e focuses or creates the Zone 3 payload, Do keeps it, Plan and Research merge markers with mandatory Before/After confirmation for arguments or framing, and all arm #agent through the tag twin without legacy tags. Guarded against note changes and invalid fences. Tags g also toggles #agent alongside the catalog accelerator without stealing a configured g sequence. Documented docs/task-card.md. No memory or vault notes edited.
npm ci and npm run build ran on 1c65d6c60147a522abb86545e597cb16e641f2c9. Focused rebuild with scripts/build-plugins.mjs buildPlugins after isolating undo in CM6 and supporting live a plus g. 342/342 focused tests passed with BOB_CLI_DIR at 959327b3bf3e504a8b70d233ad5c5a32c0438b8d (Task Card, editor, copies, startup harness). node --experimental-websocket scripts/obsidian-task-card-delegate-e2e.cjs -e /snap/bin/obsidian -r node_modules/.cache/dev-z.4.1.9-e2e.json passed 4/4 real Obsidian cases with stubbed config/preview, including separate undos of immediate disarm and Research. Initial clean deployed-vault precheck only failed on missing bob-sase, now resolved by sibling rollout and git merge --ff-only to c7bd28b633c538b6dc40e9a50784a21683c255d4. Navigation SHA256 756337d692db72987f6fe787d072b2299e519d75e560ded8793b7dcad87c7d0c main.js and a827eab0712f8bc4aacf84864b05304353a8b422b4676f228371606fc7713ad1 styles.css unchanged by fast-forward. git diff --check clean. No epic symbols. Remaining work is integrated verification, scoped deploy and phase closure via the monitor continuation.

[2026-12-20T20:59:30Z · dev-z.4.1.9--1] PROPOSED FOLLOW-UP: Review vault Git tracking of managed plugins — bob plugins list --repo "$PWD" --no-pull shows 3 tracked files for bob-sase and 4 for bob-emoji, despite the deployment convention to ignore plugin folders. All 14 plugins matched at verification. Coordinate any cleanup across hosts because untracking can delete deployed copies on other machines. No vault Git changes made here.

[2026-12-20T20:59:50Z · dev-z.4.1.9--1] Implemented block_recipes in bob-plugins. Delegate shows the recipe and derived mode. Edit (e) inserts or focuses Zone 3. Do keeps the recipe, Plan and Research merge it with explicit Before/After confirmation for arguments or framing. Each preset arms #agent, removes legacy tags and undoes in one step. Tags g disarms independently. Added docs, model tests and a scratch-vault E2E.
Monitor cpvjyqjr199s on c7bd28b633c538b6dc40e9a50784a21683c255d4 (bob-cli 959327b3bf3e504a8b70d233ad5c5a32c0438b8d) passed npm run build, npm run build:check, npm run docs:check (449 passed, 1 skipped), npm test (13225 unit passed, 9 skipped, 53 perf passed), git diff --check, 4 Delegate E2Es and xvfb-run -a npm run smoke:obsidian -- --report node_modules/.cache/dev-z.4.1.9-smoke.json. bob plugins sync --repo "$PWD" --no-pull -p bob-navigation-hotkeys after dry-run copied main.js and styles.css. Repeat dry-run 0 to copy.
The post-sync gate (--deployed-vault "$HOME/bob" --report node_modules/.cache/dev-z.4.1.9-post.json) found Ledger drift, also present on clean c7bd28b6 (which also lacked the new navigation build). Fast-forward to d4be00e88f80b745522ee13618e068f48932cc27 picked up the sibling Ledger deploy. All phase files byte-identical, no force. 154/154 targeted tests passed, git diff --check clean. With base=node_modules/.cache/dev-z.4.1.9, node --experimental-websocket scripts/obsidian-task-card-delegate-e2e.cjs -e /snap/bin/obsidian -r "$base-d4be-e2e.json" passed 4/4 real Obsidian cases using stub config/preview. xvfb-run -a npm run smoke:obsidian -- --deployed-vault "$HOME/bob" --report "$base-d4be-post.json" PASS, 14 plugins synced, 432 ms layout, 57.8 MiB peak, no crashes or exceptions. No epic symbols. Only this phase closed.

## Dependencies

- **Depends on:** [dev-z.4.1.2](dev-z.4.1.2.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.9](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.9.md) | [dev-z.4.1.9](dev-z.4.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.9--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.4.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.9.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
