# Bead: dev-16 — sase-bob real direct claim fails at bead\_draft in the mixed E2E sandbox

[Bead Pages](../README.md) / dev-16

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) · **Size:** large
**Created:** 2026-12-20 10:12:57 EST

## Description

Proposed by dev-z.3.1.4 #1. Reproduce in sase-bob with source SASE and Rust core via SASE_PYTHON_PATH and SASE_RUST_CORE_PATH, just install-venv, sase-research-artifacts 0.3.1, and BOB_E2E_BIN set to an absolute debug bob from bob-cli. Run just e2e tests/e2e/test_real_sase_claim.py. In real_sase_claim.run_claim_driver a plain #agent task with no recipe is claimed via the CLI under a simulated running agent. The claim fails before the expected attached state. The claim test predates this bridge. Comparing ClaimHarness on 7072cfc and fbc2003 produced identical lookup and direct draft payloads, and the production machine_store/draft_bead code is unchanged. The mixed tick uses injected stores but this claim invokes the real CLI. Diagnose the original exception under isolation, including the operational workspace lease, bead store setup and optional plugin environment, then fix the cause without exposing vault data or weakening the lifecycle assertions. Confirm the node through return, close and Review and run sase tool run check. If a change specific to task-owned blocks is implicated, coordinate with dev-z.3.1.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_claim.py::test_real_claim_returns_and_reaches_truthful_review_from_agent_meta`

dev-z.3.1.4 observed the same sase bead_draft failed (RuntimeError) both with the phase changes and with them stashed on 37ca679. No passing rerun in that environment was reported.

## Lineage

```mermaid
flowchart TD
    n0["dev-16: sase-bob real direct claim fails at bead_draft in the mixed E2E sandbox [open]"]
```
