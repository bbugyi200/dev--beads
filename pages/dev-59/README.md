# Bead: dev-59 — sase: agent wait -p finds no agent when given the project's display name

[Bead Pages](../README.md) / dev-59

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 20:50:52 EST

## Description

Proposed by dev-4f.1.6 (#7) and reproduced by dev-4f.1.land.

`sase agent wait -p` takes only the project key. The display name that other commands accept finds nothing, and the error blames the agent and not the project.

Fix: resolve the value the way other `-p` options do, and say so when the project itself is unknown.

---

\## Bug

- **Location:** `sase agent wait, option -p/--project`

sase agent wait -j -t 3s -p dev dev-4f.1.13 exits 2 with 'no agent wait target found'. With -p gh_bbugyi200__dev it exits 0.

A monitor that waits on agents by project name reports failure for agents that succeeded.

## Lineage

```mermaid
flowchart TD
    n0["dev-59: sase: agent wait -p finds no agent when given the project's display name [open]"]
```
