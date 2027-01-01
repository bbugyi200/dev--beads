# Bead: dev-5j — sase: test\_standing fails wherever the clock is in UTC

[Bead Pages](../README.md) / dev-5j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:53 EST

## Description

`test_a_run_waits_until_one_of_its_agents_starts` in `tests/test_bead/test_standing.py` fails on every machine whose clock is set to UTC, which includes GitHub's runners. It expects "for 2h" and gets "for 7h".

Reproduce it on any machine:

\```bash
TZ=UTC pytest tests/test_bead/test_standing.py::test_a_run_waits_until_one_of_its_agents_starts
\```

It passes with `TZ=America/New_York`. The five-hour gap is the offset between the two, so a time is written in one zone and read in the other. The test came with 234b2ad03e, and the sase Master Gate has listed it as failing since then.

First find out whether only the test mixes the zones or the wait text is also wrong for a user whose machine is in UTC. Fix the product code if it is.

---

\## CI failure

- **Node:** `tests/test_bead/test_standing.py::test_a_run_waits_until_one_of_its_agents_starts`

It fails every time with TZ=UTC and passes every time with TZ=America/New_York on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["dev-5j: sase: test_standing fails wherever the clock is in UTC [open]"]
```
