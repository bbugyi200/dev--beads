# Bead: dev-5h — sase: flag new puts the flag's bead in the wrong project from an opened checkout

[Bead Pages](../README.md) / dev-5h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:38 EST

## Description

`sase flag new` run in a sase checkout that another project's agent opened writes the flag bead to the agent's own project, not to sase.

**What happened.** In dev-4s.1.7, `sase flag new bead_contributions` ran inside sase opened from a dev workspace. It created dev-4x in the dev store. The agent had to close dev-4x and create sase-2a1 in the sase store by hand.

**Cause.** `src/sase/feature_flags/beads.py:85` and `:183` call `resolve_beads_location(cwd=cwd, require_existing=True)`. In an opened checkout that resolves to the host project's store. The registry entry it writes is still in the sase checkout, so the flag and its bead end up in different projects.

**Wanted.** The flag bead always goes to the store of the project whose registry is edited. If that store cannot be found, refuse before writing anything.

---

\## Bug

- **Location:** `src/sase/feature_flags/beads.py:85 and :183`

From an agent workspace of another project, open sase with 'sase repo open sase', cd into it and run 'sase flag new <key>': the bead is created in the other project.

The registry names a bead that lives in another project, and the sase store has no bead for the flag.

## Lineage

```mermaid
flowchart TD
    n0["dev-5h: sase: flag new puts the flag's bead in the wrong project from an opened checkout [open]"]
```
