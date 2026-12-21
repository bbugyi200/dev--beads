# Bead: dev-1f.3 — Enrich evidence at harvest and record time (sase-bob)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.3` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

harvest-links: before every evidence write (dispatch harvest, the #bob macro post-step, sase bob bind/refresh, and harvest's bind refresh), call `sase artifact resolve` with the run's project key and send {text, link} objects. Fail open to today's plain strings on any error, timeout, old sase, or old bob.

## Dependencies

- **Depends on:** [dev-1f.1](dev-1f.1.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-1f.2](dev-1f.2.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [dev-1f.4](dev-1f.4.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md) | [dev-1f.3](dev-1f.3.md) | 0 |
