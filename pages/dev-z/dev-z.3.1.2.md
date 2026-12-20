# Bead: dev-z.3.1.2 — Add sase\_block static analysis, +project override, dynamic stores, and exposure checks

[Bead Pages](../README.md) / [dev-z.3.1](dev-z.3.1.md) / dev-z.3.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.2` · **Size:** medium
**Created:** 2026-12-20 06:52:54 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

## Description

sase-bob-static-analysis-and-routing: Add bob_sase.sase_block two-pass static analysis over analyze_sase_block before qualify_exposure, enforce dual-read exclusivity against #agent_plan/#agent_research, fail closed on invalid blocks or unknown/disabled/multi +project overrides, generalize VisibilityResolver for dynamic output_stores tuples, wire derived mode/size/stores/cmdsub flags through scan, intake, commands (scan/preview), and claim, and add full unit test coverage.

## Dependencies

- **Depends on:** [dev-z.3.1.1](dev-z.3.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.3.1.3](dev-z.3.1.3.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md) | [dev-z.3.1.2](dev-z.3.1.2.md) | 0 |
