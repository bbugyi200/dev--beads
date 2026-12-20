# Bead: dev-17 — Vault Git tracks bob-emoji plugin files because .gitignore lacks its folder

[Bead Pages](../README.md) / dev-17

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 18:00:49 EST

## Description

Proposed by dev-z.4.1.1 (note 1) and corroborated by dev-z.4.1.9 (note 2) while landing epic dev-z.4.1; re-observed by the dev-z.4.1 land agent on 2026-12-20.

The vault `~/bob/.gitignore` ignores each custom plugin folder by name (block-id-prompt, bob-articles, ... task-status-cycler) but has no `.obsidian/plugins/bob-emoji/` line, so vault Git tracks four bob-emoji files, including `data.json` (runtime settings). Every `bob plugins sync` deploy then gets auto-committed by `bob vault-sync` and propagates through Git to apollo and the Mac.

bob-sase had the same gap; the dev-z.4.1 landing fixes bob-sase on its own, so this task covers bob-emoji only.

Remediation: add the ignore line, untrack the managed files (`main.js`, `manifest.json`, `styles.css`) with `git rm --cached`, and decide whether `data.json` stays tracked (it holds settings: untracking deletes it on the other hosts at their next pull). Coordinate across hosts and redeploy with `bob plugins sync -p bob-emoji` on each one. Never pass `-F`.

---

\## Bug

- **Location:** `~/bob/.gitignore (custom-plugin block, lines 84-99); .obsidian/plugins/bob-emoji/`

cd ~/projects/github/bobs-org/bob-plugins && bob plugins sync --dry-run   # warning: plugin bob-emoji vault folder .obsidian/plugins/bob-emoji has 4 tracked files ... ; cd ~/bob && git check-ignore -v .obsidian/plugins/bob-emoji/main.js  # exits 1, not ignored

Every bob-emoji deploy on athena becomes a vault commit that overwrites the other hosts' copies through Git, bypassing per-host bob plugins sync provenance. data.json settings also sync through Git.

## Lineage

```mermaid
flowchart TD
    n0["dev-17: Vault Git tracks bob-emoji plugin files because .gitignore lacks its folder [open]"]
```
