# Bead: dev-2j — sase-bob: allow a prebuilt core wheel in source checkout setup

[Bead Pages](../README.md) / dev-2j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 23:19:51 EST

## Description

The sase-bob Justfile install-source-sase always executes maturin develop --release when using source SASE. Its install-venv path has no SASE_CORE_WHEEL branch. Match the existing SASE workflow with a tested way to supply a local wheel. Document the source revision check and preserve existing source-build and published-package defaults.

---

\## Feature proposal

Support SASE_CORE_WHEEL alongside source SASE, validate explicit inputs, and demonstrate local contract tests running against a wheel built at the pinned revision without invoking the Rust compiler. The Master Gate artifact includes sase-core-sha.txt.

This reduces source environment setup time for all plugin work. It changes neither the drawer renderer nor its contract.

## Lineage

```mermaid
flowchart TD
    n0["dev-2j: sase-bob: allow a prebuilt core wheel in source checkout setup [open]"]
```
