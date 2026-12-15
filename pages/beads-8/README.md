# Bead: beads-8 — bob-sase: bootstrap sase memory and record the #bob macro and scan-routing decisions

[Bead Pages](../README.md) / beads-8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** small
**Created:** 2026-12-15 09:17:37 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-h][2] | beads-8 works in the same renamed repo; its rename note documents the athena-side project registration |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-h/README.md

<!-- sase:links:end -->

## Description

Consolidates PROPOSED FOLLOW-UPs from beads-2.7 (#4) and beads-2.8 (#4), triaged by the
beads-2 land agent. Phase workers were not allowed to edit `sase/memory/`.

bobs-org/bob-sase has no `sase/memory/` tree yet (only `sase/sase.yml`), so the first
step is `sase init memory` in that repo. Then record, through `/sase_memory_write`
(which needs Bryan's permission):

1. **The `#bob` macro design.**
   - The pre-step never blocks; problems go to the local journal
     (`$SASE_HOME/bob_sase/macro_journal.jsonl`), which `sase bob status`/`doctor`
     surface.
   - Only the fan-out lead binds.
   - The last `bob-return` block is parsed, from an 8000-char tail.
   - `waiting_hitl` is not `failed`.
2. **Scan routing.**
   - Each note decides in this order: `bob_sase.routes` override, then `sase_project:`,
     then stem, then `project_name_aliases`.
   - The first note up the parent chain wins.
   - An explicit override or `sase_project:` that names no enabled project refuses
     instead of falling through.
   - Unknown bead-store visibility counts as public.

Commits: 848b27e, 97180b4 in bob-sase.

---

\## Memory update

- **Path:** `decisions/ (bob-sase project; needs sase init memory first)`

Create bob-sase memory and add records for the #bob macro design and sase bob scan routing precedence.

## Notes

[2026-12-15T16:04:09Z · 1n0--1] RENAME (^bob subtask 1, plan:202612/sase_bob_repo_rename.md): the repo is now bobs-org/sase-bob (GitHub redirects the old name). On athena the checkout is ~/projects/github/bobs-org/sase-bob and the SASE project is now 'sase-bob' (key gh_bobs-org__sase-bob, tag +sase-bob); the old 'bob-sase' project (gh_bobs-org__bob-sase) is DISABLED and its workspace dir is gone. Open the repo with 'sase repo open sase-bob', NOT bob-sase. The alias bob-sase -> sase-bob could not be added because the disabled record still owns the name bob-sase. Unchanged by the rename: the import package bob_sase, the bob_sase: config key, the $SASE_HOME/bob_sase/ journal path, and the 'sase bob' command. The dist name is now sase-bob, so read 'bob-sase' in the description above as the repo sase-bob.

## Lineage

```mermaid
flowchart TD
    n0["beads-8: bob-sase: bootstrap sase memory and record the #bob macro and scan-routing decisions [ready]"]
```
