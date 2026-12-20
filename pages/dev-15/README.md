# Bead: dev-15 — sase-bob source test setup omits the research\_swarm provider

[Bead Pages](../README.md) / dev-15

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 10:12:38 EST

## Description

Proposed by dev-z.3.1.1 #1, dev-z.3.1.2 #1 and dev-z.3.1.3 #1. In the sase-bob checkout, use the Justfile source setup with SASE_PYTHON_PATH and SASE_RUST_CORE_PATH from sase repo open. The Justfile, pyproject dev extras and CI setup do not supply sase-research-artifacts. The capability probe in enforcement.py consults the installed macro catalog. Real-mode tests expect the provider. The scan node reports research_swarm_unavailable, test_preview_shows_all_modes_without_task_text_or_project_keys and test_research_harvest_grant_proof_and_declined_via_tick also fail, plus two test_reactions nodes on pre-epic 7072cfc. I reproduced the same five on 7072cfc and three on fbc2003 in a wheel environment where validate_task_dispatch was also missing. Use matching source core, since the published 0.46.13 wheel alone lacks that binding. Phases .1 and .2 restored the source-backed check with uv pip install --python .venv/bin/python --no-deps -e <opened sase-research-artifacts>. Make this dependency explicit and reproducible for development and CI or provide equivalent isolated fixture support while retaining real plugin contract coverage. Verify in a fresh venv using sase tool run check. Keep production capability detection fail-closed.

---

\## CI failure

- **Node:** `tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility`

The source setup installs sase and its Rust core but never installs the provider of #research_swarm. Three separate fresh environments reported detect_research_swarm_macro() false, and adding the provider to matching source builds restored the check in two phases.

## Lineage

```mermaid
flowchart TD
    n0["dev-15: sase-bob source test setup omits the research_swarm provider [open]"]
```
