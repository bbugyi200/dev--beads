# Bead: beads-c — Bob agent notes: record true run facts (host artifacts, real start/end instants, aged-out runs)

[Bead Pages](../README.md) / beads-c

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** large
**Created:** 2026-12-15 09:17:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Consolidates PROPOSED FOLLOW-UPs from beads-2.7 (#1) and beads-2.8 (#1, #2), triaged by
the beads-2 land agent. All three are gaps in how true run facts reach a Bob agent note.
They span sase, bob-cli, and bob-sase.

1. **Host-attested artifacts (beads-2.7 #1).** SASE writes `done.json` (diff_path,
   image_paths, markdown_pdf_paths, response_path) only after embedded post-steps
   finish. The `#bob` macro's record step therefore cannot see the artifact list. Also,
   `sase bob refresh` skips every note the macro already settled
   (review/review_thin/declined), so nothing ever harvests artifacts into the agent
   note's evidence.
   - Options: SASE exposes diff/response paths to post-steps; or refresh/harvest
     revisits terminal notes that lack host facts; or bob gains an `agents update`
     artifact flag.
2. **Real instants (beads-2.8 #1).** After-the-fact `sase bob bind` and `refresh` stamp
   `launched_at`, `ended_at`, and the Work Log "picked up" line at bind/refresh time,
   not when the agent really started or ended. Add `bob agents bind --launched-at` and
   `bob agents update --ended-at`, and pass SASE `started_at` / `done.json`
   `finished_at` from bob-sase.
3. **Aged-out runs (beads-2.8 #2).** `sase bob refresh` matches notes against
   `sase agent list -j -a`, which keeps only the 50 most recent finished agents per
   project. An older run bound on this host becomes `unknown` even when its `done.json`
   exists. Add a SASE lookup by agent name plus run key, or an artifacts-dir query.

The beads-2 plan defers return evidence and enforcement to epics 2–3, so plan this
alongside the dispatch epic's refresh routine.

---

\## Feature proposal

Agent notes get host-attested artifacts, real launched_at/ended_at, and end facts for runs aged out of sase agent list, across sase, bob-cli and bob-sase.

beads-2 deferred evidence and harvest to epics 2-3; the fixes need SASE post-step/data changes outside epic 1's scope.

## Notes

[2026-12-15T15:32:20Z · beads-2.land] beads-2 C4 (landing fixes): the #bob macro's `failure` finally post-step cannot carry an error summary, so failed agent notes keep the fixed event 'run ended without a return' (limitation documented in bob-sase docs/macro.md). sase 0.19.0+573 (a3d994cc75) gives embedded finally post-steps no failure: macro/workflow_executor_steps_prompt.py holds the exception in a local _deferred_error / _deferred_reject and runs the finally steps with the unchanged embedded context (:395-414). The only template globals are `root` and the runtime `wait` vars (macro/_jinja.py:68-86, axe/run_agent_exec.py:290). workflow_state.json gets step_state.error only after the finally steps (macro/workflow_executor.py:418), and done.json / error_report.md are written at run end. The only traces are the free-form sase.md <agent_type>_ERROR log entry (provider failures only) and .sase_provider_failure.json (staged handoffs only); neither is a contract. NEEDED FROM SASE: before running embedded finally post-steps, put a one-line failure summary in the embedded context (e.g. `_error`: the deferred exception's message, or 'review rejected'), or persist the failed step's error to workflow_state.json first. bob-sase would then append it (<=240 chars) to the failed event. Alternative with no SASE change: have `sase bob refresh` revisit `failed` notes whose event has no summary and append done.json `error`.

## Lineage

```mermaid
flowchart TD
    n0["beads-c: Bob agent notes: record true run facts (host artifacts, real start/end instants, aged-out runs) [ready]"]
```
