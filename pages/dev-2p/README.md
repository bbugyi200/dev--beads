# Bead: dev-2p — sase-bob docs: 8 links to bob-cli use the main branch and return 404

[Bead Pages](../README.md) / dev-2p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-2c.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 07:34:07 EST

## Description

Proposed by dev-2c.1.3 (note 3); checked by the dev-2c.1 land agent at sase-bob 76a92e7. bob-cli's default branch is master, so replace blob/main with blob/master in these links. The proposal also named #sharing-the-lock in docs/dispatch.md, but that anchor exists (an <a id> at line 1739), so leave it.

---

\## Bug

- **Location:** `docs/bob-contracts.md lines 179, 184, 189, 603; docs/dispatch.md lines 898, 1072; docs/commands.md lines 72, 108`

grep -rn 'bob-cli/blob/main' docs. The same page returns 404 on /blob/main/docs/questions.md and 200 on /blob/master/docs/questions.md.

Readers of the dispatch and contract docs cannot reach bob's own rules for TODOs, questions, email and instructions.

## Lineage

```mermaid
flowchart TD
    n0["dev-2p: sase-bob docs: 8 links to bob-cli use the main branch and return 404 [open]"]
```
