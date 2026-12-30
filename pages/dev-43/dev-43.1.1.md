# Bead: dev-43.1.1 — Set up sase-bob from a prebuilt core, with the research provider

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.1` · **Size:** medium
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 02:48:47 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

setup: In sase-bob, let `just install-venv` install a prebuilt sase-core wheel named by SASE_CORE_WHEEL, and always install the research provider in a source setup, locally and in CI. Covers dev-2j and dev-15.

## Notes

[2026-12-30T07:48:47Z · dev-43.1.1--1] Implemented dev-2j and dev-15 in sase-bob: added SASE_CORE_WHEEL support (env-var validation matrix, one-pass overrides with --reinstall-package sase-core-rs, revision comparison against sase-core-revision.txt, import sase_core_rs check) and automatic --no-deps sase-research-artifacts installation (local SASE_RESEARCH_ARTIFACTS_PATH or Git fallback) in Justfile and .github/workflows/ci.yml; updated tests/test_section_split.py, README.md, and tests/e2e/README.md; added 25 tests in tests/test_install_recipe.py. Verified fresh wheel-based .venv without cargo/rustc/maturin using Master Gate run 52682883219 wheel matching pinned 5307ec6b6e25d865977fad8a887bc683807b4a26, 504 targeted tests with SASE_CORE_WHEEL and empty HOME, tests/test_install_recipe.py across Python 3.12/3.13/3.14, and full sase tool run check (2c00b8ecd395af90d624caafde5f815f, monitor ksc8w3czjxt8): ruff check, ruff format --check, mypy, and 4556 passed, 196 skipped (92.61% coverage).

## Dependencies

- **Blocks:** [dev-43.1.3](dev-43.1.3.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-43.1.6](dev-43.1.6.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.1.md) | [dev-43.1.1](dev-43.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.1--1][1] | Verify phase scope, DECISIONS, notes, and acceptance criteria before closing | 1 |
| read-by | [agent:dev-43.1.6][2] | See what earlier phases landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.6/README.md

<!-- sase:referenced-by:end -->
