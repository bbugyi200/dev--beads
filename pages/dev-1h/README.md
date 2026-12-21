# Bead: dev-1h — chezmoi: shared sccache server keeps a deleted TMPDIR and fails every cacheable Rust build on athena

[Bead Pages](../README.md) / dev-1h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1g--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md) · **Size:** small
**Created:** 2026-12-21 17:03:55 EST

## Description

Found while diagnosing the failed dev-1g rollout gate on athena (2026-12-21).

ROOT CAUSE: `normalize_sccache_env` in chezmoi `home/lib/poseidon_cache.sh` pins the shared server's cache dir, socket and size but leaves `TMPDIR` alone. The first client to use the socket auto-starts the server, so the server keeps that client's `TMPDIR` for life. Here an agent build had exported a short-lived `TMPDIR` (`~/.cache/bob-short-tmp-<pid>`) that was later deleted. Every cacheable compile from every process then fails with `sccache: error: Failed to create temp dir` (exit 254) until the server restarts.

FIX: have `sase-rustc-wrapper` make sure the server is started with a lasting `TMPDIR` before it execs sccache, without changing the `TMPDIR` the compiler itself sees. Consider falling back to the real compiler when the server reports this error, matching the wrapper's rule that cache trouble must not break builds. Check `apollo-rustc-wrapper` for the same gap.

---

\## Bug

- **Location:** `chezmoi home/lib/poseidon_cache.sh normalize_sccache_env, home/bin/executable_sase-rustc-wrapper`

Start an sccache server with a TMPDIR that is then deleted, then run cargo build on a one-file crate with CARGO_INCREMENTAL=0: it fails with 'Failed to create temp dir'. Reproduced on a private server and on athena's shared server on 2026-12-21; the shared server showed 89 cache errors.

Every agent and human Rust build on athena that goes through the wrapper, including the sase-core rebuild inside sase update.

## Lineage

```mermaid
flowchart TD
    n0["dev-1h: chezmoi: shared sccache server keeps a deleted TMPDIR and fails every cacheable Rust build on athena [open]"]
```
