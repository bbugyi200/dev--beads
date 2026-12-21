# Bead: dev-1a — bob-cli: plugins sync refuses to reinstall a plugin whose stamped files a vault pull deleted

[Bead Pages](../README.md) / dev-1a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md) · **Size:** small
**Created:** 2026-12-21 05:39:17 EST

## Description

Proposed by the dev-z.4.1 land agent (DISCOVERED ISSUE, note 3 on dev-z.4.1, by dev-z.4.1.land--code), and reproduced live on the Mac during the dev-z.4.1 landing on 2026-12-21.

Untracking a deployed plugin's managed files in vault Git (`git rm --cached` plus a `.gitignore` line, as the bob-sase rollout did in vault commit ce5925e2b) deletes those files on every other host at its next `bob vault-sync` pull. Git never touched the ignored `.bob-deploy.json` stamp, so it stays behind. On any host that had already run `bob plugins sync` for that plugin, the next sync refuses:

    refusing to overwrite plugin bob-sase deployed at /Users/bbugyi/projects/github/bobs-org/bob-plugins on kellys-macbook-pro-local (85d9bf1, ...). deploy stamp digest does not match vault bytes. ... to overwrite, discarding the deployed build, with `bob plugins sync ... -p bob-sase -F`.

Root cause: in bob-cli `src/native/plugins/deploy.rs`, `read_prior_stamp` reports `PriorStamp::Complete { matches_vault: false }` when the stamped assets are missing. `stamp_matches_vault` requires every `present` asset to exist with the stamped sha256. `evaluate_guard` then refuses because the incoming bundle is not `exact`, even though no vault byte would be overwritten. The only remedies it offers are `-F` or moving the stamp aside by hand. The landing used the hand move: it backed up the stale Mac stamp, then synced the same bundle normally. `bob plugins sync` already warns that `untracking on one host deletes the files on the others at their next pull`, but it gives no safe recovery path.

Proposed fix: when none of the stamp's `present` managed assets exist in the vault, there is nothing to clobber. Treat that case like `PriorStamp::Missing`, so the guard permits the write and writes a fresh stamp. Keep refusing whenever any stamped asset is present with different bytes. Add a unit test next to `missing_stamp_bootstraps`, and update the `bob plugins sync` help and `docs/` wording on stamps.

---

\## Bug

- **Location:** `bob-cli src/native/plugins/deploy.rs (read_prior_stamp, stamp_matches_vault, evaluate_guard)`

1. In a scratch Git vault, deploy a plugin with `bob plugins sync -p <id>` so that `.obsidian/plugins/<id>/.bob-deploy.json` exists and is ignored by `.obsidian/plugins/*/.bob-deploy.json`.
2. Delete only the managed files (`main.js`, `manifest.json`, `styles.css`), which is what a pull of a `git rm --cached` commit does.
3. Run `bob plugins sync -p <id> --dry-run`. It refuses with "deploy stamp digest does not match vault bytes" instead of offering a clean reinstall.

Live reproduction, 2026-12-21, on the Mac (bob 0.10.0+116.g12682e3) after vault commit ce5925e2b: `bob plugins sync --no-pull -p bob-sase --dry-run` gave `0 to copy - 0 skipped - 0 unchanged - 1 errors` with the refusal above. The same refusal was first reproduced in a scratch vault by dev-z.4.1.land--code (note 3 on dev-z.4.1).


Any vault-ignore rollout for a plugin that Git already tracks leaves every other host that ran `bob plugins sync` for that plugin unable to redeploy it without `-F` or a manual stamp move. Obsidian on those hosts loses the plugin at its next restart. dev-17 (bob-emoji untracking) hits the same wall on the Mac and apollo.

## Lineage

```mermaid
flowchart TD
    n0["dev-1a: bob-cli: plugins sync refuses to reinstall a plugin whose stamped files a vault pull deleted [open]"]
```
