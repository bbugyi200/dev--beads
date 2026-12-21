# Bead: dev-1f.4 — sase bob evidence relink for backfill and repair (sase-bob)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.4` · **Size:** small
**Created:** 2026-12-21 13:45:06 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

relink: add `sase bob evidence relink (-a STEM | -A) [-n] [-j]`. It re-resolves stored evidence through the harvest-links helper and rewrites only link suffixes, through `bob agents relink` with expect guards. It is idempotent, and --dry-run shows the diff.

## Dependencies

- **Depends on:** [dev-1f.3](dev-1f.3.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [dev-1f.5](dev-1f.5.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md) | [dev-1f.4](dev-1f.4.md) | 0 |
