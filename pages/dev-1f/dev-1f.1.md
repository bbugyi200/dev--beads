# Bead: dev-1f.1 — Read-only \`sase artifact resolve\` batch command (sase)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.1` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

resolve-cli: add `sase artifact resolve -p <project> -j -- <item>...`, which turns evidence strings into verified, commit-pinned GitHub URLs with a per-item status (linked, linked_other, unverified, missing, local_only, text), checking a fetched remote. It never creates clones and never reads artifact bodies.

## Dependencies

- **Blocks:** [dev-1f.3](dev-1f.3.md) ◐ · ⧖ 2026-12-21
