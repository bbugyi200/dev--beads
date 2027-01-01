# Bead: dev-5e — sase: say when the local Rust core is newer than the pinned one

[Bead Pages](../README.md) / dev-5e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:15 EST

## Description

An agent that works on sase from its own checkout gets the local Rust core built from the newest sase-core, not from the revision in `sase-core-revision.txt`. When sase-core is ahead of sase, tests fail for reasons that have nothing to do with the agent's change, and nothing on screen says so.

**What happened.** In dev-4s.1.3 the full gate (run 844a67b666a174213bd5095987b694c8) reported 986 failures. The opened sase-core was at db0d2c65, past the pin. With the pinned core the same tree passed.

**Cause.** `_refresh-sase-core-checkout` in the Justfile (line 1300 at 75b0ec03bc) fast-forwards the checkout, and the check after it only refuses a core that lacks the pin. A core past the pin is accepted silently.

**Wanted.** Print one clear line when the built core is past the pin, naming both revisions and how to build the pinned one. Building the pin by default is the stronger option; decide which when you take the task.

---

\## Feature proposal

Print one line naming both revisions when the local core build is past sase-core-revision.txt, or build the pinned revision.

The epic is about bead followers and only ran into this; fixing it changes a tool every sase agent uses.

## Lineage

```mermaid
flowchart TD
    n0["dev-5e: sase: say when the local Rust core is newer than the pinned one [open]"]
```
