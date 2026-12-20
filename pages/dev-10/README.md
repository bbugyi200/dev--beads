# Bead: dev-10 — sase: just check symvision fails on sase-bob URI pragmas when sase/repos/linked/sase-bob is absent

[Bead Pages](../README.md) / dev-10

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.land/README.md) · **Size:** small
**Created:** 2026-12-19 21:45:17 EST

## Description

Proposed by dev-z.1.1.6 (#1), dev-z.1.1.7 (#1) and dev-z.1.1.9 (#1) during the
dev-z.1.1 epic, and reproduced by dev-z.1.1.land on sase master b8b793ccbb
(`sase tool run check` run 59101acf4e6a97e6063d0dd7ea5514c6).

In a sase checkout that has no `sase/repos/linked/sase-bob` (for example an
agent-opened `sase repo open sase` checkout, which only links `sase-core`),
`just _lint-symvision` fails with five errors and stops `just check` at the
symvision stage:

    Error: symvision pragma in src/sase/agent/bead_binding.py:14: external repository 'https://github.com/bobs-org/sase-bob.git' does not reference symbol 'BeadBindingError'
    ... BeadBindingConflictError (:19), BindTurnBeadResult (:24), bind_turn_bead (:33)
    ... src/sase/bead/approved_launch.py:270 launch_proc_status

Root cause: 640e39937d (sase-20d.2, "verify turn binding against the linked
Bob adapters") made `_lint-symvision` pass
`--external-repo-path sase/repos/linked/sase-bob` unconditionally. The
Justfile comment says the pragmas are checked against sase-bob "when open",
but when the directory is absent symvision reports every URI pragma as
unreferenced instead of skipping the check. None of the failing files were
touched by dev-z.1.1.

Fix: only pass `--external-repo-path` when the linked checkout exists (or
have `_setup` link sase-bob the way it links sase-core), so checkouts without
sase-bob neither fail nor silently weaken the check where sase-bob is open.

---

\## CI failure

- **Node:** `just _lint-symvision (src/sase/agent/bead_binding.py, src/sase/bead/approved_launch.py URI pragmas)`

Deterministic: the same five errors appear on every run without the linked checkout (dev-z.1.1.6 on clean 50780fac82, dev-z.1.1.7 on 3f2f0ccef1, dev-z.1.1.9, and dev-z.1.1.land on b8b793ccbb); it is a path/configuration failure, not timing.

## Lineage

```mermaid
flowchart TD
    n0["dev-10: sase: just check symvision fails on sase-bob URI pragmas when sase/repos/linked/sase-bob is absent [open]"]
```
