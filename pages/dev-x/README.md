# Bead: dev-x — Finish Go live 3 on Mac: sign and install Bob Mac Capture with Snipstop and verify signposts

[Bead Pages](../README.md) / dev-x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** small
**Created:** 2026-12-19 08:02:40 EST

## Description

Carries forward the keychain-blocked Go live 3 Mac installation from `dev-q.8` and `dev-q.9 #1` after `dev-q` landed and verified all `bobs-org/bob-mac-capture` Snipstop code (`f81cf855`, macOS 26 CI run `50420958564` green; current `main` is `2571e66a`, which includes `f81cf855` plus 4 newer record-card/rules commits) and deployed `snipstop` (`be532a50`), `~/.config/snipstop/snippets.yml`, SASE, and Neovim across athena, apollo, and mac. Requires a GUI-unlocked Mac login keychain session (or an approved gate after unlocking `login.keychain-db`).

---

\## Feature proposal

Complete the signed Mac installation and post-install verification of `Bob Mac Capture.app` with Snipstop from a GUI-unlocked login keychain session:
1. Verify `./Scripts/install.sh --check-signing` exits 0 (was exit 77 over SSH while `login.keychain-db` was locked).
2. Verify pinned `snipstop` (`be532a50`) and `~/.config/snipstop/snippets.yml` (`snipstop check --profile capture`, 221 Capture spellings).
3. Verify the missing-binary `--` -> em-dash fallback in isolation without moving the live binary.
4. Build, sign, and install `Bob Mac Capture.app` into `~/Applications` via `./Scripts/install.sh --target ~/Applications` from audited `bobs-org/bob-mac-capture` (`2571e66a` or current verified `main` containing `f81cf855`), confirming exact installed commit SHA and strict code signature.
5. Capture fresh signposts from the verified app process and run `Scripts/capture-perf-report --input` confirming nonempty samples within budgets: warm snippet-tab <= 16 ms, snippet-picker-open <= 100 ms, and keystroke-to-paint p95 <= 50 ms and <= 120% of baseline (pre-install 4h baseline had 23 paint samples, p95 83.595 ms). Report aggregates only (no personal triggers/bodies).

All Snipstop code, golden-vector replay (3564 portable tests), docs, and macOS 26 CI in `bob-mac-capture` landed cleanly in `dev-q.4`, and all automated multi-host cutovers (Snipstop, SASE, Neovim, 5-shim removal) completed in `dev-q.9` / `dev-q.land`. Non-interactive SSH cannot unlock Mac's `login.keychain-db` (exit 77) or run `swift test` (missing XCTest in SSH toolchain), so the final local Mac app sign and install is tracked here for a GUI-unlocked session.

## Lineage

```mermaid
flowchart TD
    n0["dev-x: Finish Go live 3 on Mac: sign and install Bob Mac Capture with Snipstop and verify signposts [open]"]
```
