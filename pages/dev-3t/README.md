# Bead: dev-3t — sase-bob: just check fails mypy with the released sase 0.20.0

[Bead Pages](../README.md) / dev-3t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:39:19 EST

## Description

Proposed by dev-35.1.10 (note 1), which saw it at aad76c6. The dev-35.1 land agent reproduced it at 1050fb8 in a new venv. Not caused by that epic.

Without `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH`, `just install-venv` takes sase from PyPI, now 0.20.0. mypy then reports 4 errors in `src/bob_sase/sase_api.py` (lines 286, 288, 2772 and 2782), for `delivered_by`, `bead_create_supports_works_on` and `BeadWorksOn`. The names are only in unreleased sase, and the code detects them at run time.

Either type these optional imports so that mypy passes with and without them, or wait for a sase release that has them and raise the floor in pyproject.toml.

---

\## CI failure

- **Node:** `mypy src/bob_sase/sase_api.py`

mypy reports the same 4 errors every time in a new venv with sase 0.20.0 from PyPI, and none with source sase.

## Lineage

```mermaid
flowchart TD
    n0["dev-3t: sase-bob: just check fails mypy with the released sase 0.20.0 [open]"]
```
