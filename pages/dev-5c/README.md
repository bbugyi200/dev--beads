# Bead: dev-5c — sase: two SASE homes can share a launch scratch key and claim each other's runners

[Bead Pages](../README.md) / dev-5c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 20:51:26 EST

## Description

Proposed by dev-4f.1.13 (#5). Cause confirmed in source by dev-4f.1.land on sase b25e0b4049.

`_managed_agent_scratch_env` builds the launch scratch key from the project name, `ws<N>` and the launch time in seconds. `process_tree.py` uses that key to find a run's processes, and it looks at every process on the machine. Two SASE homes with the same project name can launch into the same workspace number in the same second and then share a key.

dev-4f.1.13 hit this with parallel end-to-end tests: a retry said "it can still write to workspace #11" about another world's runner. The sase-bob tests avoid it with a project name per world.

Fix: add something that identifies the SASE home, such as a short hash of its path, to the key.

---

\## Bug

- **Location:** `src/sase/agent/_launch_spawn_env.py: _managed_agent_scratch_env; src/sase/agent/process_tree.py`

Launch from two SASE homes that have a project of the same name, with the same workspace number, in the same second. Both runners get one SASE_LAUNCH_SCRATCH_KEY.

Parallel test worlds refuse retries or could stop each other's runners. One home per user is not affected.

## Lineage

```mermaid
flowchart TD
    n0["dev-5c: sase: two SASE homes can share a launch scratch key and claim each other's runners [open]"]
```
