# Bead: dev-z.4.1 — Author, read and delegate task sase blocks in Obsidian

[Bead Pages](../README.md) / [dev-z.4](dev-z.4.md) / dev-z.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.land`
**Created:** 2026-12-20 14:19:12 EST · **Closed:** 2026-12-21 05:41:39 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/obsidian_sase_surfaces.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-17][2] | dev-z.4.1's landing fixes the same vault .gitignore gap for bob-sase |
| related | [bead:dev-1a][3] | found and worked around during the dev-z.4.1 bob-sase vault rollout (Mac stamp moved aside) |
| related | file:explicit:26f77ebd1bae2f338b38b325 | attached via sase artifact create --bead |
| related | file:explicit:66a4a4474a984fdb1e3dd357 | attached via sase artifact create --bead |
| related | file:explicit:6d803158700c84870b2c2b10 | attached via sase artifact create --bead |
| related | file:explicit:9bb370c887ba4cbcafc49f8a | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-17/README.md
[3]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1a/README.md

<!-- sase:links:end -->

## Description

Obsidian understands the Zone 3 sase block Bob CLI now writes: plugin twins agree with bob-cli on fence ownership and placement, a new bob-sase plugin gives sase blocks resident sase lsp highlighting, completion, diagnostics, hover and a compact at-rest recipe card (lexical fallback on mobile), #agent renders as a violet capsule, Task Card Delegate edits recipes without clobbering them, and Snipstop sase-scope snippets expand inside sase blocks. Everything ships through bob plugins sync with chezmoi registering bob-sase and fixing forw.

## Notes

[2026-12-20T23:02:15Z · dev-z.4.1.land] FOLLOW-UP TRIAGE (dev-z.4.1 land agent): (1) dev-z.4.1.1 #1 and dev-z.4.1.9 #2, bob-emoji tracked in vault Git: not caused by this epic; filed task dev-17 (bug, small, ready). (2) dev-z.4.1.2 #2, repeat the deployed-vault smoke after the bob-sase deploy: declined as resolved, since dev-z.4.1.4/.5/.6/.8/.9/.10 all passed xvfb-run -a npm run smoke:obsidian -- --deployed-vault $HOME/bob after bob-sase was deployed. (3) dev-z.4.1.3 #1, code-bracket glyph chevrons overlap: caused by the active legend dev-z (path set in dev-z.2), recorded as a DISCOVERED ISSUE on dev-z instead of a task. (4) dev-z.4.1.5 #1/#2 and dev-z.4.1.9 #2, bob-sase tracked in vault Git and disabled in Obsidian: caused by this epic (the rollout skipped the documented vault .gitignore step that bob-snippets' rollout followed on 2026-12-19), so it stays epic work in the landing tale. (5) dev-z.4.1.6 #1, Jinja semantic tokens in sase-core: not caused by this epic (it was scoped as needing no sase-core change and met highlighting lexically); filed task dev-18 (feature, medium, ready). (6) dev-z.4.1.10 #1, intermittent api.taskLinks typed-keystroke p95 perf failures: not caused by this epic (block-id-prompt untouched); filed task dev-19 (flake, small, ready). No NO COMMIT notes on any child.

[2026-12-20T23:04:53Z · dev-z.4.1.land] LANDING FINDING (epic-caused, remaining work): inside a direct-child sase payload, typing # opens Obsidian's core tag EditorSuggest (app.workspace.editorSuggest current V4/core, visible .suggestion-container showing 'task') at the same time as the bob-sase completion popover from dev-z.4.1.7. Whichever opens last owns the Obsidian keymap scope stack. Once the server is warm (for example after one bob-sase:show-hover), the core suggest scope (ArrowUp/Down, PageUp/Down, Home/End, Ctrl+P/N, Enter, Escape, Tab) sits above bob-sase's Ctrl+n/p scope. Its Keymap.onKeyEvent calls preventDefault, so SaseCompletion.onKey bails on event.defaultPrevented. Esc leaves the popup open (8/8 with Vim off and 4/4 with Vim on, bob-snippets on or off), and Enter or Tab insert Obsidian's '#task' tag instead of the sase item. In the cold ordering both popups are visible at once. Ctrl+[ and Ctrl+Space still work. npm run test:e2e:sase misses this: it uses the fake server, dismisses with Ctrl+[ after typing #, and Esc only after quick-fix. Repro: file:explicit:6d803158700c84870b2c2b10 (run with DIAGLINE=0 SNIPPETS=0 VIM=0 HOVER=1 LOOPS=4 and the wrappers file:explicit:66a4a4474a984fdb1e3dd357 and file:explicit:26f77ebd1bae2f338b38b325). The real-LSP smoke file:explicit:9bb370c887ba4cbcafc49f8a otherwise passed on bob-plugins 85d9bf18: tokens (10-type legend), diagnostics, hover, completion, rs/wb snippets bound to +dev, prose inert, card in Reading and Live Preview, and the no-sase fallback, all with zero renderer exceptions. Second finding, also epic-caused: the bob-sase rollout never added .obsidian/plugins/bob-sase/ to the vault .gitignore (bob-snippets' rollout did on 2026-12-19), so vault-sync has tracked its 3 managed files since 15:41, and bob-sase is not enabled in community-plugins.json. Both are planned as the landing tale.

[2026-12-20T23:27:17Z · dev-z.4.1.land--code] DISCOVERED ISSUE: The Phase 4a vault rollout put the three Git-tracked bob-sase assets beside an ignored .bob-deploy.json on athena. git rm --cached keeps those files on the committing checkout, but a pull on a host with a prior deployment stamp deletes the three files and leaves that stamp. Reproduced in a scratch vault with bob 0.10.0+116.g12682e3 by syncing bob-sase, moving only main.js, manifest.json and styles.css aside and running the identical sync with --dry-run. It refused with "deploy stamp digest does not match vault bytes". bob-cli 15cde8c1 src/native/plugins/deploy.rs stamp_matches_vault requires every present asset. A host without a stamp can reinstall normally. Do not assume all machines can reinstall after a Git pull or use force. The interaction matters for dev-17 as well.

[2026-12-21T10:41:39Z · dev-z.4.1.land] LANDED by the dev-z.4.1 land agent (resumed run, 2026-12-21).

VERIFY:
- All 10 phases are closed and every child note was addressed. No child has a NO COMMIT note. The work follows delegate_presets = block_recipes.
- Phase commits carry bead IDs: bob-plugins 98d195ff..85d9bf18 (11 commits), bob-cli 79ac8daf, chezmoi 0deea0d7 and 35e962f7.
- All 22 fixture mirrors are byte-identical to bob-cli 12682e39, whose tests/fixtures is unchanged since 15cde8c1.

INTEGRATION: none needed. Since the epic started, bob-plugins has nothing past 85d9bf18, bob-cli has gcal-only commits (b32cd7cc, 15cde8c1, 12682e39), and chezmoi has nothing past the epic's own commits.

RESUMED LANDING TALE (plan:202612/dev_z41_landing.md):
- Recovery: the first tale coder, dev-z.4.1.land--code, crashed on a sase-update ImportError during its monitor handoff, so the monitor never ran. Its bob-plugins fix was evicted with workspace 12 and recovered from the rescue patch under ~/.sase/rescue/202612/20261221T101302Z-ws12-external-gh-bobs-org-bob-plugins-81bae4e3.
- The fix: the new fragment plugins/bob-sase/src/068-suggest-guard.js wraps app.workspace.editorSuggest.trigger. It closes core EditorSuggest inside direct-child sase payloads (including mobile, the no-sase fallback and enabled:false), delegates everywhere else, and restores the original on unload. Docs were updated, plus unit, perf and E2E tests.
- Verification: build:check and docs:check passed. npm test passed 13,254 unit tests and 54/55 perf tests. The one perf failure was the taskLinks p95 flake dev-19 (+1 recorded); it passed twice on retry with the tree unchanged.
- E2E: test:e2e:sase passed, and its new assertion fails on the unfixed 85d9bf18 bundle. test:e2e:snippets passed 428 assertions, and smoke:obsidian passed.
- Real-LSP smoke file:explicit:9bb370c887ba4cbcafc49f8a passed in both variants: real (escLoop 12/12 closed) and nosase.
- Land repro file:explicit:6d803158700c84870b2c2b10 passed 4/4 loops for each of Escape, Enter and Tab, with Vim and snippets both off and both on. Escape leaves '#' and keeps Vim insert mode, Enter and Tab accept #actstat, and the core suggest stays closed.
- Deploy: bob plugins sync -p bob-sase on athena (no -F) copied main.js, and the following dry run reported 3 unchanged. The deployed-vault smoke passed.

VAULT (enable_bob_sase = enable):
- Vault commit ce5925e2b adds .obsidian/plugins/bob-sase/ to .gitignore between bob-project-tasks/ and bob-snippets/, untracks main.js, manifest.json and styles.css with git rm --cached (athena kept its copies), and appends bob-sase to community-plugins.json. The edits were made under bob_sync.lock and pushed by bob vault-sync.
- git check-ignore names .gitignore:95. bob plugins sync --dry-run now warns only about bob-emoji (dev-17).
- Other hosts: apollo pulled and dropped its Git-delivered copy. It has no stamp and no Obsidian, so a future sync reinstalls cleanly.
- The Mac pulled within 25 s. Its stale ignored stamp from its 85d9bf18 deploy then made bob plugins sync refuse with "deploy stamp digest does not match vault bytes", reproducing DISCOVERED ISSUE note 3 live. None of the stamped files were left, so nothing could be clobbered.
- Mac recovery: the stale stamp was moved to ~/.local/state/bob-cli/plugin-backups/20261221-053815-stale-stamp-dev-z.4.1/bob-sase/ on the Mac. An ordinary bob plugins sync --no-pull -p bob-sase (no -F) then reinstalled the Mac's 85d9bf18 bundle and wrote a fresh stamp, and the following dry run reported 3 unchanged. The Mac vault is clean, the folder is ignored and bob-sase is enabled.
- The Mac picks up the suggest-guard fix at its next bob plugins sync, which pulls the landing commit. Any host takes effect after an Obsidian restart.

FOLLOW-UP TRIAGE:
- dev-17: bob-emoji tracked in vault Git. Filed earlier as a ready small bug.
- dev-18: sase-core Jinja semantic tokens. Ready medium feature.
- dev-19: taskLinks perf flake. Ready; +1 recorded today.
- The code-bracket glyph overlap was recorded as a DISCOVERED ISSUE on dev-z.
- dev-z.4.1.2's repeat-smoke proposal was declined: it was resolved by later phases' deployed-vault smokes and again by today's deployed smoke.
- The bob-sase vault-tracking and enablement proposals (dev-z.4.1.5 notes 1-2, dev-z.4.1.9 note 2) were resolved by ce5925e2b above.
- New: dev-1a, a ready small bug. bob-cli plugins sync refuses to reinstall a plugin whose stamped files a vault pull deleted. It is not caused by this epic, which only exposed it; the epic's instance was fixed operationally on the Mac. It is linked to dev-17, which will hit the same guard.

CLOSEOUT: sase bead epic-symbols lists no entries for dev-z.4.1 or dev-z.4. The dev repo has no Justfile, so just symvision is unavailable.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4.1.land/README.md) | [dev-z.4.1](dev-z.4.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@4b179b3`](https://github.com/bbugyi200/dev--plans/commit/4b179b363ba32a8d41650684036bfa3f91a10809) | chore(plans): mark obsidian\_sase\_surfaces and dev\_z41\_landing done (dev-z.4.1) | [dev-z.4.1](dev-z.4.1.md) | 2026-12-21 05:43:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.land][1] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:dev-z.land][2] | Need the child epic notes and close evidence | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
