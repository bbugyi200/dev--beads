# Bead: beads-d — bob-plugins: unit tests ENOENT on bob-cli fixtures outside a bob-cli-relative layout

[Bead Pages](../README.md) / beads-d

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** small
**Created:** 2026-12-15 09:18:01 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.9 (PROPOSED FOLLOW-UP #1), triaged by the beads-2 land agent.

In a sase external checkout of bob-plugins (`sase/repos/external/gh/bobs-org/bob-plugins`),
12 `npm run test:unit` cases fail with ENOENT:

- gap notes
- snooze
- walks planned-today
- offer_close
- task_wikilinks prose vectors

They read canonical bob-cli fixtures from `<repo>/../../../tests/fixtures`, which exists
only in a bob-cli-relative layout. The failure reproduces identically on clean base
master 15221d09, so it is unrelated to the agent chips.

Fix: resolve the canonical fixture dir through `BOB_CLI_DIR` or a sibling `../bob-cli`,
as `scripts/docs-check.sh` does, or skip with a teaching message.

---

\## Bug

- **Location:** `bob-plugins unit tests reading <repo>/../../../tests/fixtures`

sase repo open gh:bobs-org/bob-plugins; npm run test:unit -> 12 ENOENT failures (clean base 15221d09)

Agents cannot get a green unit-test run for bob-plugins from an external checkout

## Lineage

```mermaid
flowchart TD
    n0["beads-d: bob-plugins: unit tests ENOENT on bob-cli fixtures outside a bob-cli-relative layout [ready]"]
```
