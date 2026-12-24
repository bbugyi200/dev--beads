# Bead: dev-1t.1.5 — End-to-end checks in a real gateway and real Obsidian

[Bead Pages](../README.md) / [dev-1t.1](dev-1t.1.md) / dev-1t.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.dev-1t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.research.dev-1t.plan.md) · **Assignee:** `dev-1t.1.5` · **Size:** medium
**Created:** 2026-12-23 15:30:25 EST · **Closed:** 2026-12-23 21:19:52 EST
**Plan:** [202612/obsidian\_plan\_reader.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_plan_reader.md)

## Description

verify: Prove the finished reader against a private SASE gateway and in a real Obsidian with a scratch vault, commit those checks, and fix what they find.

## Notes

[2026-12-24T02:19:27Z · dev-1t.1.5] Landed (bob-plugins, bob-ledger-tools 1.207.1): scripts/e2e-epic5-gateway-driver.cjs reads raw bytes and has plan-read/plan-answer (it refuses to approve); scripts/agent-plan-gateway-e2e.cjs (npm run test:e2e:agent-plan-gateway) and scripts/obsidian-agent-plan-e2e.cjs (npm run test:e2e:agent-plan) are new, documented in docs/develop/validation.md. The real-Obsidian run found only style defects, all fixed in styles.css: the close button covered the top of the "Needs you" pill, Obsidian paragraph margins opened big gaps in the reader, the Properties fold sat outside the text column, and radios sat too high. The preview script now fails if those parts stop lining up. Approval was tested only against the stub gateway, never a real one: the first real approval from the reader is still Bryan's to make.

[2026-12-24T02:19:31Z · dev-1t.1.5] The DISCOVERED ISSUE on epic note #1 (sase-bob gateway e2e did not expect the plan attachment download) is fixed in sase-bob tests/e2e/real_sase_gateway.py. The gateway suite passes 6 of 6 with BOB_E2E_BIN set.

[2026-12-24T02:19:37Z · dev-1t.1.5] PROPOSED FOLLOW-UP: the note version sheet probably shows the same oversized paragraph gaps — Obsidian's ".markdown-rendered p" outranks the one-class .bob-snapshot-inert-p rule. Fixed here only inside the plan reader (.bob-snapshot-inert-document) because the epic decided snapshots = no. Inferred from the shared CSS, not checked in the version sheet.

[2026-12-24T02:19:42Z · dev-1t.1.5] PROPOSED FOLLOW-UP: no new task needed, corroboration only — sase-bob default tests are red on clean base 654edd4 in a source-backed venv, with the same failures with and without this phase's change: test_reactions.py (10) and test_mirror_tooling.py (1), test_macro_workflow.py (6), and test_harvest.py failures plus setup errors. dev-1m tracks the stale test_reactions/test_mirror_tooling assertions, dev-15 the missing research provider, dev-6 the sase-core-rs 0.44.2 pin. The six test_macro_workflow.py failures were not traced to one of these. test_harvest.py did not finish within 280 s, so its full count is unknown.

[2026-12-24T02:19:52Z · dev-1t.1.5] Verified on the final tree, bob-ledger-tools 1.207.1. Private real gateway (SASE 0.47.0, throwaway state): 5 of 5 checks pass — bytes match the stored plan, feedback with a changed decision is recorded, an edit after loading is refused with the text kept, a bad value shows the reason from SASE, nothing written to the vault. Real Obsidian on athena from a fresh temporary clone, since removed: 8 of 8 checks pass, including the approval against the stub gateway. Unit tests 14,283 pass, 0 fail, 35 skipped; perf 66 of 66; build check, manifest validation and docs:check pass. Deployed with bob plugins sync (no -F); the vault copy is byte-identical. sase-bob: gateway suite 6 of 6, ruff and mypy clean; its default unit tests are red on the clean base too (dev-1m, dev-15). No real plan was approved.

## Dependencies

- **Depends on:** [dev-1t.1.4](dev-1t.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-1t.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md) | [dev-1t.1.5](dev-1t.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1t.1.5][1] | Check for changes before writing the closing notes | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md

<!-- sase:referenced-by:end -->
