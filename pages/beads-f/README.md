# Bead: beads-f — sase: killing an agent row kills its live gate decision run, and accepted\_failed gates skip turn.branches.failed

[Bead Pages](../README.md) / beads-f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** large
**Created:** 2026-12-15 09:18:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.10 (PROPOSED FOLLOW-UP #10), triaged by the beads-2 land agent.

At 08:51:30 on 2026-12-15, Bryan killed the `beads-2.10--plan` agent row from the TUI
(proc hqbgwxgp4vgw, agent.cleanup). That apparently SIGTERMed the live gate decision run
e5j2fa5j8366, which the same session owned; the gate's Mac option exited -15 at
08:52:41.

Gate custom-949f1d43 then sat at `accepted_failed` with `owner_liveness=dead`. None of
its declared `turn.branches` failed/stopped follow-ups launched (proc settlement
`followup=null`), so nothing recorded the outcome until a relaunched bead agent noticed.

Expected:

- Killing an agent leaves a running gate turn alone, or warns first.
- An accepted-then-failed decision routes to `turn.branches.failed`.

---

\## Bug

- **Location:** `sase agent cleanup (TUI kill) and gate turn settlement`

Kill (TUI) the agent row that owns a running gate decision turn -> decision run SIGTERMed, gate accepted_failed, followup=null (gate custom-949f1d43, 2026-12-15 08:51)

Accepted gate actions can fail silently with no follow-up or record

## +1 Evidence

> **+1** by `1n1.f1` · 2026-12-15 12:36:14 EST
> **Observed since:** 2026-12-15 12:17:16 EST
>
> Independent repro with no agent kill (1n1.f1, 2026-12-15). Gate custom-162f1b25-0fbe-4414-8dce-00325681f867 (beads-1.1 dev--research rebuild) was approved via Telegram at 10:59 EST. Its approve option exited 1 at its own preflight because other +dev agents were running; nothing changed. The journal ends with attempt_failed then option_failed. The gate declares turn.branches.failed, a follow-up meant to wait for idle and re-gate, but that follow-up never launched, and the gate turn does not appear in 'sase gate list -a'. Impact: the beads-1 epic stalled for about 80 minutes with no live agent until Bryan relaunched beads-1.1 by hand from the TUI at 12:20, and the stall blocked the ^bob chain's v2 rename. Workaround in place: the watcher ~/sase-watch/beads1-v2-handoff/watch.sh resumes approved beads-1 gates that refused only at a busy-agents preflight.

## Lineage

```mermaid
flowchart TD
    n0["beads-f: sase: killing an agent row kills its live gate decision run, and accepted_failed gates skip turn.branches.failed [ready]"]
```
