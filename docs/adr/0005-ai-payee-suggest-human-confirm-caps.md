# ADR 0005 — AI payee suggest with human confirm and hard monthly caps

**Status:** Accepted (direction and controls); **Proposed** for exact monthly Luna suggestion allowance *N*  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Bank memos rarely match YNAB payees. AI can suggest payees for unknowns, but auto-writing LLM output to a user’s budget is unsafe, and unbounded Foundry calls destroy margin. Users may start with zero learned rules and map leftovers by hand.

## Decision

1. **Match order:** exact/fuzzy match to the user’s **saved YNAB payees** (and learned rules) first — **no AI cost**.
2. **Unknowns (free):** Foundry **gpt-6-luna** via Semantic Kernel **suggest-only**, **no web-search tool**; suggestions grounded on the user’s payee list. User may also map leftovers by hand ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).
3. **Unknowns (paid):** optional user-initiated merchant web-search report; still suggest-only from the user’s payee list; still human confirm.
4. **Human confirm:** no auto-commit of AI suggestions to YNAB in v1 (optional “auto-approve high confidence” only if later added, default **off**). Review is required before commit even when the user maps by hand.
5. **Hard per-user monthly caps** on free Luna suggestions (server-enforced; soft warn ≈80%, hard block at 100%). Exact **N** is **TBD until pricing freeze** (see [ADR 0007](0007-pricing-trial-and-stripe-phasing.md)).
6. Also cap **max unknowns per import** (e.g. order-of-magnitude 50 — finalize with pricing freeze) so one batch cannot burn a month.
7. Meter each Foundry/SK suggest call with `user_id`, tokens, latency, outcome, and whether web search ran; failed provider errors should not consume quota (or refund on failure).
8. Count **1** against the free Luna cap when a no-web suggest call runs for an unknown payee (a batch can consume multiple). Paid web search is a separate credit meter, per unique merchant.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. No AI: matcher + manual map only** | Safest and cheapest. Users can research merchants themselves and teach the matcher. | Rejected as the only free AI surface. The user locked limited raw Luna suggests on free, without the web tool. Manual map remains available. |
| **B. AI-first matching before rules/fuzzy** | Could “just ask the model” for every row. | Rejected. Exact/fuzzy/rule match is free and auditable. AI is for leftovers only. |
| **C. Auto-commit high-confidence AI suggestions to YNAB** | Faster import, less review UI. | Rejected for v1. Writing model output into a budget without confirm is unsafe. Optional auto-approve, if ever added, stays default off. |
| **D. Unbounded Foundry calls, recover cost in the subscription** | Simpler quotas. | Rejected. One large import can burn a month of margin. Caps, max unknowns per import, and refunds on provider failure are required. |
| **E. Rules first, Luna suggest-only, human confirm, hard caps** | Keeps AI as enrichment, not the pipeline. | **Chosen.** Review UI is required. Free Luna has no web tool. Paid web search is a separate entitlement in ADR 0008. Exact *N* stays Proposed. |

## Consequences

- Review UI is required for AI rows (accept / edit / skip) and for manual maps.
- Learning updates keyword→payee maps **only after** explicit confirm.
- Product can demo AI-103 (plugins, grounding, HITL, telemetry) without making AI the pipeline.
