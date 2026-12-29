# Bead: dev-3o — sase-bob: five real-SASE e2e cases fail on main

[Bead Pages](../README.md) / dev-3o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:38:22 EST

## Description

Proposed by dev-35.1.5 (note 2), dev-35.1.6 (note 2) and dev-35.1.9 (note 1), which each saw the same failures on a clean base (a6e5caa, 957d0c5, aad76c6). The dev-35.1 land agent saw them again at 277a1c7 with source sase 6196901933 and a debug bob from bob-cli e1c2fae23. Not caused by that epic.

- `test_real_sase_capture.py::test_research_highlights_captures_only_canonical_adds_once`, 3 cases: the expected call list has no `bob agents show`, which the chezmoi research capture script now makes twice. The test looks out of date.
- `test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs`: "private research lead mismatch", because `request.lead_agent` is empty. Cause not known.
- `test_real_sase_mirror.py::test_real_mirror_tooling_proofs_cover_flicker_claim_edges_and_digest`: "flicker cli leaked forbidden marker 1". Cause not known. Find out first whether text really leaks or the marker check is out of date.

The other real-SASE cases pass. Set up the environment as tests/e2e/README.md says, including sase-research-artifacts, or many research cases fail too.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs`

The same five cases failed with the same messages in every run at a6e5caa, 957d0c5, aad76c6 and 277a1c7, also on clean checkouts and also when each file ran alone.

## Lineage

```mermaid
flowchart TD
    n0["dev-3o: sase-bob: five real-SASE e2e cases fail on main [open]"]
```
