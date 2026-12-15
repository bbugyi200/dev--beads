# Bead: beads-b — bob-cli docs: give the reference pages at the 6000-word cap real headroom

[Bead Pages](../README.md) / beads-b

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** medium
**Created:** 2026-12-15 09:17:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.4 (PROPOSED FOLLOW-UP #3), triaged by the beads-2 land agent.

Three bob-cli reference pages sit at the 6000-word docs-lint cap:
`docs/reference/configuration.md` (5999), `json-outputs.md` (5999), and
`vault-format.md` (5998). Every new feature then has to trim unrelated prose.

Beads-2 felt this directly. Its agent-note phase could only add a tree entry and a
table row to `vault-format.md`, not the section the plan asked for. bob-plugins'
`bob-ledger-tools.md` was also at 5999/6000 and needed a trim for the agent-chip docs.

Move dense subsections into budget-exempt contract pages, or split the pages, so each
regains real headroom.

---

\## Feature proposal

Move dense subsections of configuration.md, json-outputs.md and vault-format.md into budget-exempt contract pages so each regains headroom.

Pre-existing docs budget pressure; beads-2 only worked around it.

## Lineage

```mermaid
flowchart TD
    n0["beads-b: bob-cli docs: give the reference pages at the 6000-word cap real headroom [ready]"]
```
