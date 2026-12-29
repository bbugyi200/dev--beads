# Bead: dev-3c — sase: a commit workflow unit test clones the real research sidecar over SSH

[Bead Pages](../README.md) / dev-3c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:13:31 EST

## Description

Proposed by dev-2z.1.1 (PROPOSED FOLLOW-UP #2) and triaged by the dev-2z.1 land agent.

A unit test in sase reaches the real network. During `sase tool run check` 1ab387a87f933f47e0d44ec124d51a89 a `git clone` child carried this test's name in `PYTEST_CURRENT_TEST` and fetched the live research sidecar over SSH for more than six minutes, into a temporary test home.

The test patches the prompt archive and the agent publication. Something else on the commit path still reaches the machine's sidecar publication. Find that path, then use a local fixture repository or a stub. Check the other tests that share `_configure_publication`.

---

\## Bug

- **Location:** `tests/test_commit_workflow_publication_outcomes.py::test_deferred_prompt_archive_rides_the_durable_agent_publication`

Run that test on a machine with SSH access to the research sidecar, and watch for a git clone child process that carries the test's name in PYTEST_CURRENT_TEST.

Checks are slow and depend on the network and on the machine's SSH access.

## Lineage

```mermaid
flowchart TD
    n0["dev-3c: sase: a commit workflow unit test clones the real research sidecar over SSH [open]"]
```
