# ADR 0005 — AI payee suggest with human confirm and hard monthly caps

**Status:** Accepted (direction and controls); **Proposed** for free Luna cap **50** unique merchants / month and the per-import Luna cap  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Bank memos rarely match YNAB payees. AI can suggest payees for unknowns, but auto-writing LLM output to a user’s budget is unsafe, and unbounded Foundry calls destroy margin. Users may start with zero learned rules and map leftovers by hand.

A first import can leave many unmatched merchants. Luna must stay capped, and the user must choose when those calls run. Paid web search is a separate meter ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).

## Decision

1. **Match order:** exact/fuzzy match to the user’s **saved YNAB payees** (and learned rules) first — **no AI cost**.
2. **Unknowns (free):** Foundry **gpt-6-luna** via Microsoft Agent Framework **suggest-only**, **no web-search tool**; suggestions grounded on the user’s payee list. User may also map leftovers by hand ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Paid users keep this no-web Luna path.
3. **Unknowns (paid):** optional user-initiated merchant web-search report; still suggest-only from the user’s payee list; still human confirm. Web search is never auto-run.
4. **Human confirm:** no auto-commit of AI suggestions to YNAB in v1 (optional “auto-approve high confidence” only if later added, default **off**). Review is required before commit even when the user maps by hand.
5. **Hard per-user monthly Luna cap:** Proposed **50 unique unmatched merchants / month**, no web tool. Server-enforced; soft warn ≈80%, hard block at 100%. Exact **50** stays **Proposed** until pricing freeze (see [ADR 0007](0007-pricing-trial-and-stripe-phasing.md)). When the cap is hit, the user maps by hand.
6. **UI trigger (Accepted):** after match, the preview shows unmatched merchants. The user may **multi-select** merchants and request Luna suggest. An **auto-suggest unmatched merchants with Luna** toggle exists and is **off by default**. Auto-suggest runs no-web Luna only, and only while monthly and per-import quota remain.
7. Also cap **max unique unmatched merchants sent to Luna per import** so one batch cannot burn the month. Exact per-import figure is **Proposed**; it cannot exceed remaining monthly Luna quota. The old order-of-magnitude 50 example was a per-import cap; **50** is now the Proposed **monthly** Luna figure, so the per-import cap must be set separately.
8. Meter each Foundry / Agent Framework suggest call in Postgres with `user_id`, `import_job_id`, `ai_run_id`, tokens, latency, outcome, and whether the web tool was enabled. A paid web-search run also stores `tool_usage.web_search.num_requests`. App Insights traces the call. Postgres remains the quota record. Failed provider errors should not consume quota (or refund on failure). Log redaction and retention live in the [ARD](../ard.md).
9. Count **1** against the free Luna cap when a no-web suggest runs for one **unique unmatched merchant**, whether the user multi-selected it or the auto-suggest toggle requested it. Several rows of the same merchant in one import count once. Exact/fuzzy/rule matches count **0**. Paid web search is a separate credit meter, per unique merchant.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. No AI: matcher + manual map only** | Safest and cheapest. Users can research merchants themselves and teach the matcher. | Rejected as the only free AI surface. The user locked limited raw Luna suggests on free, without the web tool. Manual map remains available. |
| **B. AI-first matching before rules/fuzzy** | Could “just ask the model” for every row. | Rejected. Exact/fuzzy/rule match is free and auditable. AI is for leftovers only. |
| **C. Auto-commit high-confidence AI suggestions to YNAB** | Faster import, less review UI. | Rejected for v1. Writing model output into a budget without confirm is unsafe. Optional auto-approve, if ever added, stays default off. |
| **D. Unbounded Foundry calls, recover cost in the subscription** | Simpler quotas. | Rejected. One large import can burn a month of margin. Caps, a per-import Luna cap, and refunds on provider failure are required. |
| **E. One shared bucket of ~50 for Luna or web search** | One number for the user to understand. | Rejected. Free Luna and paid web search have different cost and product jobs. Web search stays a separate credit meter. |
| **F. Auto-run no-web Luna on every unmatched merchant by default** | Fewer clicks after upload. | Rejected as the default. A first import can spend the month’s cap before the user looks at the preview. Auto-suggest is allowed only as an opt-in toggle, default off. |
| **G. Multi-select only; no auto-suggest toggle** | Strictest user control of quota. | Rejected as the only trigger. Multi-select stays available. Users who want Luna on all leftovers may turn the toggle on. |
| **H. Rules first, Luna suggest-only, human confirm, monthly cap, multi-select plus default-off auto Luna** | Keeps AI as enrichment, not the pipeline. Caps the real cost risk in D. | **Chosen.** Review UI is required. Free Luna has no web tool. Paid web search is a separate entitlement in ADR 0008. Exact **50** and the per-import Luna cap stay Proposed. |

## Consequences

- Review UI is required for AI rows (accept / edit / skip) and for manual maps.
- Preview UI needs merchant multi-select, a default-off Luna auto-suggest toggle, and a visible remaining monthly Luna quota.
- Learning updates keyword→payee maps **only after** explicit confirm.
- Product can demo AI-103 (plugins, grounding, HITL, telemetry) without making AI the pipeline.
- Quota meters live in Postgres. Web-search cost uses Foundry `num_requests`. Logging must not store memos, tokens, or raw prompts ([ARD](../ard.md)).
