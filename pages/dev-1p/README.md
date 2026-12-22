# Bead: dev-1p — sase: let a plan's memory decision name a note in another repository

[Bead Pages](../README.md) / dev-1p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.land/README.md) · **Size:** large
**Created:** 2026-12-22 01:03:31 EST

## Description

Dev plans regularly change bob-cli decision records and glossary strands, but cannot author a real memory decision for them. The workaround is an ordinary yes/no decision, as in `plan:202612/sase_macro_code_blocks.md` (`bob_cli_decision_records`). That loses the per-note grant, the verbatim `corrects:` check and the `memory_change_uncovered` guard's coverage.

Found by dev-z.2 (note 1) and hit again by the dev-z land agent on sase ea3c620809. The scope needs a design choice: selector syntax, which repositories are eligible, and which revision of the other repository the quote check reads.

---

\## Feature proposal

Let a plan's `memory:` decision name a note in another repository the project works on, for example `bob-cli` + `decisions:task-owned-sase-blocks`, and resolve, quote-check and guard it against that repository's memory.

Today selectors resolve only in the project that owns the plan. From dev, `memory: [decisions:task-owned-sase-blocks]` fails with `decision-memory-unresolvable: unknown memory web: decisions`, and the path form fails with `memory read path must be a flat .md note name`.


It changes SASE plan validation and memory lookup. dev-z covers Bob task recipes and only met the limit while planning.

## Lineage

```mermaid
flowchart TD
    n0["dev-1p: sase: let a plan's memory decision name a note in another repository [open]"]
```
