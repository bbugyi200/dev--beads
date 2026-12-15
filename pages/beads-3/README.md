# Bead: beads-3 — bob-cli: regenerate stale docs/reference/glossary.md so just docs-check passes

[Bead Pages](../README.md) / beads-3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Created by:** [bbugyi200.athena.beads-2.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md) · **Size:** small
**Created:** 2026-12-15 00:04:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | beads-2's in-flight bob-cli phases (2.3, 2.5) run just docs-check and will hit this pre-existing glossary drift until it is fixed |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

\## Where

bob-cli `master` at `e42e4c3e` (and `ef5368e3`, which rebased the beads-2.4 agents commit on top of it).

\## What fails

`just docs-check` stops at its second stage:

\```
docs-check: generated drift
Plugin documentation inventory is up to date.
out of date: docs/reference/glossary.md (run just docs-gen)
docs-check: FAILED (generated drift, exit 1)
\```

`uv run --project tools/docs bob-docs gen -c` reports the same single file. No other generated file is stale.

\## Root cause

Commit `72aec4ea` ("docs(memory): describe the merged Outline in the prose glossary") edited the
`sase/memory/glossary/` strands `cabinet.md`, `prose-album.md`, and `prose-card.md` but did not run
`just docs-gen`. So the generated `docs/reference/glossary.md` no longer matches its sources.

\## Fix

From a bob-cli checkout on current master, run `uv run --project tools/docs bob-docs gen` (or
`just docs-gen`), confirm that only `docs/reference/glossary.md` changes, commit it, and rerun
`just docs-check`.

Verified during the beads-2.4 conflict repair: with only that file regenerated, every later
docs-check stage passed (strict build, links, tutorial, media determinism, 449 docs unit tests).
Because docs-check stops at the first failure, those later stages are hidden on master until this
is fixed.

---

\## CI failure

- **Node:** `bob-cli: just docs-check (generated drift: docs/reference/glossary.md)`

The failure is deterministic. The generator's inputs (`sase/memory/glossary/**`, `tools/docs/bob_docs`) and its output (`docs/reference/glossary.md`) are byte-identical to upstream `e42e4c3e`, and `bob-docs gen -c` reports the drift every time. Regenerating the file makes the stage pass.

## Lineage

```mermaid
flowchart TD
    n0["beads-3: bob-cli: regenerate stale docs/reference/glossary.md so just docs-check passes [ready]"]
```
