# ADR 0005 — AI payee suggest with human confirm and hard monthly caps

**Status:** Accepted (direction and controls); **Proposed** for exact monthly suggestion allowance *N*  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Bank memos rarely match YNAB payees. AI can suggest payees for unknowns, but auto-writing LLM output to a user’s budget is unsafe, and unbounded Foundry calls destroy margin.

## Decision

1. **Match order:** exact/fuzzy match to the user’s **saved YNAB payees** (and learned rules) first — **no AI cost**.
2. **Unknowns:** Azure AI Foundry model via Semantic Kernel **suggest-only**; suggestions grounded on the user’s payee list (+ starter maps as designed).
3. **Human confirm:** no auto-commit of AI suggestions to YNAB in v1 (optional “auto-approve high confidence” only if later added, default **off**).
4. **Hard per-user monthly caps** on AI suggestions (server-enforced; soft warn ≈80%, hard block at 100%). Exact **N** is **TBD until pricing freeze** (see [ADR 0007](0007-pricing-trial-and-stripe-phasing.md) for Proposed figures).
5. Also cap **max unknowns per import** (e.g. order-of-magnitude 50 — finalize with pricing freeze) so one batch cannot burn a month.
6. Meter each Foundry/SK suggest call with `user_id`, tokens, latency, outcome; failed provider errors should not consume quota (or refund on failure).
7. Count **1** against the cap when a suggest call runs for an unknown payee (a batch can consume multiple).

## Consequences

- Review UI is required for AI rows (accept / edit / skip).
- Learning updates keyword→payee maps **only after** explicit confirm.
- Product can demo AI-103 (plugins, grounding, HITL, telemetry) without making AI the pipeline.
