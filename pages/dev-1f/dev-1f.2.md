# Bead: dev-1f.2 — Renderer-owned evidence links in agent notes (bob-cli)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.2` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

note-links: `--evidence-json` items may be {text, link} objects. bob checks the URL against a policy and appends one renderer-owned suffix after the inert text. The parser strips the suffix, `show -f json` adds evidence_links[], every writer keeps the links, and a new links-only `bob agents relink` verb rewrites them.

## Dependencies

- **Blocks:** [dev-1f.3](dev-1f.3.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md) | [dev-1f.2](dev-1f.2.md) | 0 |
