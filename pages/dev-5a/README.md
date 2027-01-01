# Bead: dev-5a — sase: a host update during a running command mixes old code with new built-in config

[Bead Pages](../README.md) / dev-5a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** large
**Created:** 2026-12-31 20:51:03 EST

## Description

Proposed by dev-4f.1.10 (#6). Seen once, live, on athena. dev-4f.1.land did not reproduce it.

A `sase` process that is already running keeps its old Python modules but reads `default_config.yml` from disk when it needs it. When the host checkout moves in between, the two disagree.

On 2026-12-31 the approval of launch-e413482e-a97d-40bd-80ea-d6faec803121 was accepted at 07:07:30. The host checkout moved from 91bc5342ac to 4ccfd8195f at 07:08:00. The dispatch then failed with "Unknown macro tag land_task", because the new file had a tag that the loaded code did not know. No agent started, and the approval was spent. A fresh process on 4ccfd8195f loads the same file without an error.

Two ways to fix it: load code and built-in config from one revision, or skip an unknown tag on a built-in macro with a warning. Needs a design choice.

---

\## Bug

- **Location:** `src/sase/default_config.yml as read by a long-running sase process`

Start a sase command that loads macros late, move the editable host checkout to a commit that adds a macro tag, then let the command go on: 'Unknown macro tag <tag>'.

An approved launch is spent with dispatch_status failed, and no agent starts.

## Lineage

```mermaid
flowchart TD
    n0["dev-5a: sase: a host update during a running command mixes old code with new built-in config [open]"]
```
