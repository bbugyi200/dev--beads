# Bead: dev-z.3.1.1 — Upgrade BobClient v2 requests, SaseBlock models, bob bead fields, and analyzer adapter

[Bead Pages](../README.md) / [dev-z.3.1](dev-z.3.1.md) / dev-z.3.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.1` · **Size:** medium
**Created:** 2026-12-20 06:52:54 EST · **Closed:** 2026-12-20 07:22:15 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

## Description

sase-bob-contracts-and-schema: Upgrade BobClient CONTRACTS["agents requests"] to accept schema versions (1, 2) with fail-closed validation on v2 sase_block fields and unsupported versions, add SaseBlock/SaseBlockDiagnostic models with exact sha256 verification, add optional sase_block and sase_block_digest data fields on bob task_type_spec and bob_task_fields, add the lazy sase.macro.sase_block adapter and capability check in sase_api.py and health.py, and update fixtures and unit tests.

## Notes

[2026-12-20T12:21:57Z · dev-z.3.1.1] PROPOSED FOLLOW-UP: sase-bob .venv setup needs sase-research-artifacts too — without `uv pip install --python .venv/bin/python --no-deps -e <opened sase-research-artifacts>` five research-mode unit tests (test_harvest, test_reactions x2, test_scan, test_preview_area_check) fail on a clean tree with research_swarm_unavailable; add it to the epic setup note / phase worker instructions

[2026-12-20T12:22:01Z · dev-z.3.1.1] PROPOSED FOLLOW-UP: tests/fixtures/bob/agents_requests_v2.json is hand-derived from the v1 recording (real sha256 revisions, v1 request digests carried over); re-record the agents_requests*.json set against a debug bob-cli with tools/record_bob_fixtures.py in the e2e/docs phase so digests include bobs v2 sase_block framing

[2026-12-20T12:22:15Z · dev-z.3.1.1] Implemented in sase-bob: BobClient agents requests accepts schema 1 and 2 (fail-closed on v2 without sase_block, tampered sha256 revision, versions 0/3+); SaseBlock/SaseBlockDiagnostic models + sase_block_digest; optional sase_block/sase_block_digest bob task-type fields with paired exact-digest bob_task_fields; lazy sase.macro.sase_block adapter (SaseBlockAnalyzerImpl, FakeSaseBlockAnalyzer, detect_sase_block_support) and doctor checks sase_block.analyzer / sase_block.requests; real v2 fixture + v3 future-version fixture; unit and contract tests. Verified: sase tool run check passed in sase-bob (ruff, ruff format, mypy, 1360 passed, 90.41% coverage).

## Dependencies

- **Blocks:** [dev-z.3.1.2](dev-z.3.1.2.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md) | [dev-z.3.1.1](dev-z.3.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.3.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-z.3.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
