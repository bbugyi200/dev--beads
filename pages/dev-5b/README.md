# Bead: dev-5b — sase: approving a plan from an agent with {{ wait.\* }} logs a traceback and archives the raw prompt

[Bead Pages](../README.md) / dev-5b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 20:51:15 EST

## Description

Proposed by dev-4f.1.13 (#4). Confirmed in source by dev-4f.1.land on sase b25e0b4049.

When a plan is approved, `run_agent_exec_plan_accept.py` expands the planner's prompt for the archive with `expand_prompt_for_spec`. That call passes no `wait` variable, so any prompt with `{{ wait.* }}` fails. SASE logs "Spec prompt expansion failed, using raw prompt" with a traceback ("'wait' is undefined") and archives the raw prompt. The approval works.

This is older than dev-4f.1: a hand-written `%wait` prompt with `{{ wait.chats }}` and `#plan` has it too. But the owner of every task swarm that plans now has `{{ wait.results | tojson }}` in its prompt, so each of those approvals logs it.

Decide what the archive should show. Rendered results contain local file paths and the archive can be public, so keeping the expression as written is the safer choice.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_exec_plan_accept.py:226 and src/sase/sdd/_expand.py`

Launch an agent with %wait, {{ wait.results }} and #plan, then approve its plan. The sase-bob e2e scenario 'plan' in tests/e2e/test_real_sase_swarms.py shows it.

Noise in the log, and an archived prompt without its macros expanded. Nothing fails.

## Lineage

```mermaid
flowchart TD
    n0["dev-5b: sase: approving a plan from an agent with {{ wait.* }} logs a traceback and archives the raw prompt [open]"]
```
