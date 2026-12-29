# Bead: dev-3x — sase: identify\_checkout looks a project up by its short name and misses the live lease of a GitHub project

[Bead Pages](../README.md) / dev-3x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3l--code](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3l.md) · **Size:** small
**Created:** 2026-12-29 12:53:32 EST

## Description

`identify_checkout` in `src/sase/workspace_provider/_ownership_identity.py` can miss a live lease when it has to infer the ownership context from the checkout marker.

It picks the project with `project or marker.project_name or marker.project_key`, so the short name wins. `coerce_project_file` then looks for `~/.sase/projects/dev/dev.sase`. The lease of a GitHub project is recorded under its key, in `~/.sase/projects/gh_bbugyi200__dev/gh_bbugyi200__dev.sase`. No claim is found, and the machine mutation is refused:

`WorkspaceOwnershipError: machine mutation refused ... checkout has no matching live workspace claim`

A read-only probe on two machines found no project file under the short name for any of the five GitHub projects tried (dev, love, bob-cli, sase, body).

It fails closed, and callers that pass an `operation_context` never reach it. sase-bob had six writers that dropped the context. Their commits were refused, while `auto_commit_bead_store` logged a warning and returned False, so the uncommitted close stayed in the leased clone and blocked every later sync there. sase-bob now passes the context (found and fixed in dev-3l), so this is only about the fallback.

Likely fix: resolve the project file by `marker.project_key` first, and fall back to the short name.

---

\## Bug

- **Location:** `src/sase/workspace_provider/_ownership_identity.py: identify_checkout, coerce_project_file`

Lease a machine store of a GitHub project (key gh_<owner>__<name>) and commit with mutation_origin="machine" and no operation_context. The live claim is not found and WorkspaceOwnershipError is raised.

Any machine writer that relies on the fallback has its commit refused, although it holds the lease. It fails closed; writers that pass a context are not affected.

## Lineage

```mermaid
flowchart TD
    n0["dev-3x: sase: identify_checkout looks a project up by its short name and misses the live lease of a GitHub project [open]"]
```
