# Bead: dev-2k — sase: handle the macro language server when setting up a prebuilt core wheel

[Bead Pages](../README.md) / dev-2k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 23:20:36 EST

## Description

The SASE_CORE_WHEEL branches in Justfile _setup and _install-venv install the Python extension only. The same Master Gate artifact contains sase-macro-lsp and sase-core-sha.txt. CI copies the binary separately in .github/actions/setup-sase/action.yml. Provide equivalent local setup for the matching binary and a single actionable diagnostic when unavailable. Retain real parity coverage and avoid hiding CI failures. In check a473c79b529a63389546079354eb6590 all 137 errors have the same explicit missing-binary message from tests/_macro_directive_completion_parity_lsp_session.py. With the binary installed the phase got 144 passed.

---

\## Bug

- **Location:** `sase Justfile _setup and _install-venv with SASE_CORE_WHEEL, tests/_macro_directive_completion_parity_lsp_session.py`

At 002968c3c0 extract the sase-core-wheel artifact from Master Gate 52049780405. In a fresh checkout set SASE_CORE_WHEEL to the absolute wheel path, run just install-venv, and check for .venv/bin/sase-macro-lsp. Run .venv/bin/python -m pytest tests/test_macro_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match.

Anyone testing from the CI wheel can get 137 misleading parity failures, even when the artifact contains the correct LSP.

## Lineage

```mermaid
flowchart TD
    n0["dev-2k: sase: handle the macro language server when setting up a prebuilt core wheel [open]"]
```
