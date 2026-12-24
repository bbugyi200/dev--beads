# Bead: dev-22 — bob-cli: docs-check counts the wait for a compile slot against its 10-minute build limit

[Bead Pages](../README.md) / dev-22

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1t.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 21:53:35 EST

## Description

Proposed by dev-1t.1.3 (#3) and reproduced by the dev-1t.1 land agent. dev-1t.1.2 hit it twice as well. Not caused by that epic.

`resolve_bob_binary` gives `cargo build --locked --bin bob` 600 seconds. On apollo, the rustc wrapper first waits for a shared compile slot, and that wait counts against the limit. On a busy machine the gate fails before the tutorial, media, and documentation unit test stages run, and the error does not say that no compile happened.

It affects `just docs-check` in bob-cli and `npm run docs:check` in bob-plugins.

Workaround: set `BOB_BIN` to a built `bob`. For bob-plugins, `~/.cache/bob-plugins-docs/target/debug/bob` works once a build has finished there.

Fix: do not count the queue wait, or raise the limit well above it, and name `BOB_BIN` in the timeout message.

---

\## Bug

- **Location:** `bob-cli tools/docs/bob_docs/sandbox.py, resolve_bob_binary`

Run `npm run docs:check` in bob-plugins on apollo while other agents compile. On 2026-12-24 the wrapper printed "waiting for compile slot crate=bob_cli" from 0 s to 540 s. Then the gate exited 2 with "cargo build --locked --bin bob timed out after 10 minutes", after 11 min 47 s. With `BOB_BIN` set, the same tree passed every gate in 3 min 44 s.


Agents on apollo cannot finish the docs gate for bob-cli or bob-plugins while other builds run.

## Lineage

```mermaid
flowchart TD
    n0["dev-22: bob-cli: docs-check counts the wait for a compile slot against its 10-minute build limit [open]"]
```
