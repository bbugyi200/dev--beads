# Bead: dev-1w — sase-bob on the MacBook is too old for its bob, so Delegate previews fail

[Bead Pages](../README.md) / dev-1w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1v](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1v/README.md) · **Size:** small
**Created:** 2026-12-23 15:52:16 EST

## Description

Root cause: the MacBook's `sase-bob` checkout is at `490f3ba` (2026-12-20), while its `bob` is `0.10.0+211`. That `bob` answers `bob agents requests` with schema_version 3. The installed `sase-bob` understands only 1 and 2. `sase bob doctor` on the MacBook reports this as an error on `contract.agents-requests`. It also warns that `bob_sase.dispatch.default_model` is an unknown key, another sign of the old plugin.

The same preview command succeeds on apollo, where both sides use v3.

Scope: update the MacBook's sase install so `sase-bob` matches its `bob` (preview with `sase update -n` first), then confirm `sase bob doctor` shows no error and the preview returns modes. Not checked: that updating is enough to make Delegate arm in Obsidian.

Found while working on dev-1v. It is unrelated to the SASE gateway.

---

\## Bug

- **Location:** `MacBook sase-bob install; contract.agents-requests`

On the MacBook run: sase bob preview --task <any open task locator> -f json. It exits 1 with preview_unavailable. Then run sase bob doctor to see the contract error.

Delegate on the Task Card cannot arm tasks from Obsidian on the MacBook. Dispatch on athena and apollo is unaffected.

## Lineage

```mermaid
flowchart TD
    n0["dev-1w: sase-bob on the MacBook is too old for its bob, so Delegate previews fail [open]"]
```
