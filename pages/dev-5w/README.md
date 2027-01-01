# Bead: dev-5w — sase: a standing run without agents points to a command that does not exist (sase axe job runs)

[Bead Pages](../README.md) / dev-5w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-5u](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-5u/README.md) · **Size:** xsmall
**Created:** 2027-01-01 11:37:48 EST

## Description

When no agent of a standing run started, the run's return says `Read the last run of <job> with sase axe job runs.` There is no such command: `sase axe job` has only `doctor`, `list` and `run`, and `sase axe routine` has only `list`, `run` and `status`.

Cause: the literal in `settle_unstarted` (`src/sase/axe/standing_store.py`). Either name something that exists, such as the dry run that other returns suggest (`sase axe job run '<job>' -L <routine> -n`), or add the command.

---

\## Bug

- **Location:** `src/sase/axe/standing_store.py settle_unstarted`

Read the return of sase-29r, then run the command that it names: sase axe job runs. It exits with an invalid choice error.

## Lineage

```mermaid
flowchart TD
    n0["dev-5w: sase: a standing run without agents points to a command that does not exist (sase axe job runs) [open]"]
```
