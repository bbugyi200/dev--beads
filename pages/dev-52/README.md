# Bead: dev-52 — sase: serve file: evidence at an address the Agent Card can open

[Bead Pages](../README.md) / dev-52

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4z--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4z.md) · **Size:** large
**Created:** 2026-12-31 15:08:33 EST

## Description

The Agent Card in Obsidian (bob-plugins, dev-4z) now lists every item an agent returned as evidence. Commits, plans, research and beads open in the browser. A `file:` reference cannot: `sase artifact` reports it as `local_only`, and its viewer needs a terminal. So its row copies `sase artifact open <ref>` for Bryan to run on the right machine.

Give an indexed `file:` artifact an `https://` address that opens it, on the machine that holds it. Then bob-cli can write the usual `· [open ↗](URL)` suffix, and the card needs no change except that the host must be listed in `agents.evidence_link_hosts`.

Things to settle in the plan:
- Who may open it. The paired mobile gateway already serves attachments to a device with a token, but a browser link carries no token.
- Private files must stay private, and must not become readable by anyone who has the link.
- The card refuses addresses with an explicit port, on purpose. Use one without a port, or change that rule in bob-cli and bob-plugins together.
- What the link does when the machine is off or the file is gone.

---

\## Feature proposal

SASE serves an indexed file: artifact at an https address, so its evidence row on the Agent Card opens it like a commit or a plan.

dev-4z changes only the two Obsidian plugins. This needs a new SASE service with its own access rules.

## Lineage

```mermaid
flowchart TD
    n0["dev-52: sase: serve file: evidence at an address the Agent Card can open [open]"]
```
