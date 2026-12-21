# Bead: dev-z.4.1 — Author, read and delegate task sase blocks in Obsidian

[Bead Pages](../README.md) / [dev-z.4](dev-z.4.md) / dev-z.4.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.land`
**Created:** 2026-12-20 14:19:12 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/obsidian_sase_surfaces.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-17][2] | dev-z.4.1's landing fixes the same vault .gitignore gap for bob-sase |
| related | file:explicit:26f77ebd1bae2f338b38b325 | attached via sase artifact create --bead |
| related | file:explicit:66a4a4474a984fdb1e3dd357 | attached via sase artifact create --bead |
| related | file:explicit:6d803158700c84870b2c2b10 | attached via sase artifact create --bead |
| related | file:explicit:9bb370c887ba4cbcafc49f8a | attached via sase artifact create --bead |

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-17/README.md

<!-- sase:links:end -->

## Description

Obsidian understands the Zone 3 sase block Bob CLI now writes: plugin twins agree with bob-cli on fence ownership and placement, a new bob-sase plugin gives sase blocks resident sase lsp highlighting, completion, diagnostics, hover and a compact at-rest recipe card (lexical fallback on mobile), #agent renders as a violet capsule, Task Card Delegate edits recipes without clobbering them, and Snipstop sase-scope snippets expand inside sase blocks. Everything ships through bob plugins sync with chezmoi registering bob-sase and fixing forw.

## Notes

[2026-12-20T23:02:15Z · dev-z.4.1.land] FOLLOW-UP TRIAGE (dev-z.4.1 land agent): (1) dev-z.4.1.1 #1 and dev-z.4.1.9 #2, bob-emoji tracked in vault Git: not caused by this epic; filed task dev-17 (bug, small, ready). (2) dev-z.4.1.2 #2, repeat the deployed-vault smoke after the bob-sase deploy: declined as resolved, since dev-z.4.1.4/.5/.6/.8/.9/.10 all passed xvfb-run -a npm run smoke:obsidian -- --deployed-vault $HOME/bob after bob-sase was deployed. (3) dev-z.4.1.3 #1, code-bracket glyph chevrons overlap: caused by the active legend dev-z (path set in dev-z.2), recorded as a DISCOVERED ISSUE on dev-z instead of a task. (4) dev-z.4.1.5 #1/#2 and dev-z.4.1.9 #2, bob-sase tracked in vault Git and disabled in Obsidian: caused by this epic (the rollout skipped the documented vault .gitignore step that bob-snippets' rollout followed on 2026-12-19), so it stays epic work in the landing tale. (5) dev-z.4.1.6 #1, Jinja semantic tokens in sase-core: not caused by this epic (it was scoped as needing no sase-core change and met highlighting lexically); filed task dev-18 (feature, medium, ready). (6) dev-z.4.1.10 #1, intermittent api.taskLinks typed-keystroke p95 perf failures: not caused by this epic (block-id-prompt untouched); filed task dev-19 (flake, small, ready). No NO COMMIT notes on any child.

[2026-12-20T23:04:53Z · dev-z.4.1.land] LANDING FINDING (epic-caused, remaining work): inside a direct-child sase payload, typing # opens Obsidian's core tag EditorSuggest (app.workspace.editorSuggest current V4/core, visible .suggestion-container showing 'task') at the same time as the bob-sase completion popover from dev-z.4.1.7. Whichever opens last owns the Obsidian keymap scope stack. Once the server is warm (for example after one bob-sase:show-hover), the core suggest scope (ArrowUp/Down, PageUp/Down, Home/End, Ctrl+P/N, Enter, Escape, Tab) sits above bob-sase's Ctrl+n/p scope. Its Keymap.onKeyEvent calls preventDefault, so SaseCompletion.onKey bails on event.defaultPrevented. Esc leaves the popup open (8/8 with Vim off and 4/4 with Vim on, bob-snippets on or off), and Enter or Tab insert Obsidian's '#task' tag instead of the sase item. In the cold ordering both popups are visible at once. Ctrl+[ and Ctrl+Space still work. npm run test:e2e:sase misses this: it uses the fake server, dismisses with Ctrl+[ after typing #, and Esc only after quick-fix. Repro: file:explicit:6d803158700c84870b2c2b10 (run with DIAGLINE=0 SNIPPETS=0 VIM=0 HOVER=1 LOOPS=4 and the wrappers file:explicit:66a4a4474a984fdb1e3dd357 and file:explicit:26f77ebd1bae2f338b38b325). The real-LSP smoke file:explicit:9bb370c887ba4cbcafc49f8a otherwise passed on bob-plugins 85d9bf18: tokens (10-type legend), diagnostics, hover, completion, rs/wb snippets bound to +dev, prose inert, card in Reading and Live Preview, and the no-sase fallback, all with zero renderer exceptions. Second finding, also epic-caused: the bob-sase rollout never added .obsidian/plugins/bob-sase/ to the vault .gitignore (bob-snippets' rollout did on 2026-12-19), so vault-sync has tracked its 3 managed files since 15:41, and bob-sase is not enabled in community-plugins.json. Both are planned as the landing tale.

[2026-12-20T23:27:17Z · dev-z.4.1.land--code] DISCOVERED ISSUE: The Phase 4a vault rollout put the three Git-tracked bob-sase assets beside an ignored .bob-deploy.json on athena. git rm --cached keeps those files on the committing checkout, but a pull on a host with a prior deployment stamp deletes the three files and leaves that stamp. Reproduced in a scratch vault with bob 0.10.0+116.g12682e3 by syncing bob-sase, moving only main.js, manifest.json and styles.css aside and running the identical sync with --dry-run. It refused with "deploy stamp digest does not match vault bytes". bob-cli 15cde8c1 src/native/plugins/deploy.rs stamp_matches_vault requires every present asset. A host without a stamp can reinstall normally. Do not assume all machines can reinstall after a Git pull or use force. The interaction matters for dev-17 as well.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md) | [dev-z.4.1](dev-z.4.1.md) | 0 |
