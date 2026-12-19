# ADR 0005 — AI payee suggest with human confirm and hard monthly caps

**Status:** Accepted (direction and controls); **Proposed** for free Luna cap **250** unique merchants / month and per-import Luna cap **50**  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Bank memos rarely match YNAB payees. AI can suggest payees for unknowns, but auto-writing LLM output to a user’s budget is unsafe, and unbounded Foundry calls destroy margin. Users may start with zero learned rules and map leftovers by hand.

A first import can leave many unmatched merchants. Luna must stay capped, and the user must choose when those calls run. For selected merchants the user may choose no-web Luna or web search. Web search is a separate meter ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).

## Decision

1. **Match order:** exact/fuzzy match to the user’s **saved YNAB payees** (and learned rules) first — **no AI cost**.
2. **Unknowns (Luna):** Foundry **gpt-6-luna** via Microsoft Agent Framework **suggest-only**, **no web-search tool**; suggestions grounded on the user’s payee list. User may also map leftovers by hand ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Every user keeps this no-web Luna path.
3. **Unknowns (web search):** optional user-initiated merchant web-search report, chosen instead of no-web Luna for those merchants; still suggest-only from the user’s payee list; still human confirm. Web search is never auto-run. Choosing web search spends the web-search credit meter only.
4. **Human confirm:** no auto-commit of AI suggestions to YNAB in v1 (optional “auto-approve high confidence” only if later added, default **off**). Review is required before commit even when the user maps by hand.
5. **Hard per-user monthly Luna cap:** Proposed **250 unique unmatched merchants / month**, no web tool. Server-enforced; soft warn ≈80%, hard block at 100%. Exact **250** stays **Proposed** until pricing freeze (see [ADR 0007](0007-pricing-trial-and-stripe-phasing.md)). When the cap is hit, the user maps by hand or uses a remaining web-search credit.
6. **UI trigger (Accepted):** after match, the preview shows unmatched merchants. For selected merchants the user chooses **no-web Luna**, which spends the monthly Luna quota, or **web search**, which spends the separate web-search credit meter. The user may also map by hand. An **auto-suggest unmatched merchants with Luna** toggle exists and is **off by default**. Turning it on shows a warning: Luna runs with no web search, it spends the Luna quota, and this import can use up to the per-import cap or the remaining monthly quota, whichever is smaller. Auto-suggest runs no-web Luna only, and only while monthly and per-import quota remain.
7. **Per-import Luna cap:** Proposed **50 unique unmatched merchants** sent to no-web Luna in one import. It cannot exceed remaining monthly Luna quota.
8. Meter each Foundry / Agent Framework suggest call in Postgres with `user_id`, `import_job_id`, `ai_run_id`, tokens, latency, outcome, and whether the web tool was enabled. A web-search run also stores `tool_usage.web_search.num_requests`. App Insights traces the call. Postgres remains the quota record. Failed provider errors should not consume quota (or refund on failure). Log redaction and retention live in the [ARD](../ard.md).
9. Count **1** against the free Luna cap when a no-web suggest runs for one **unique unmatched merchant**, whether the user multi-selected it or the auto-suggest toggle requested it. Several rows of the same merchant in one import count once. Exact/fuzzy/rule matches count **0**. A web-search report for that merchant spends the web-search credit meter only. The two meters are separate.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. No AI: matcher + manual map only** | Safest and cheapest. Users can research merchants themselves and teach the matcher. | Rejected as the only free AI surface. The user locked limited raw Luna suggests on free, without the web tool. Manual map remains available. |
| **B. AI-first matching before rules/fuzzy** | Could “just ask the model” for every row. | Rejected. Exact/fuzzy/rule match is free and auditable. AI is for leftovers only. |
| **C. Auto-commit high-confidence AI suggestions to YNAB** | Faster import, less review UI. | Rejected for v1. Writing model output into a budget without confirm is unsafe. Optional auto-approve, if ever added, stays default off. |
| **D. Unbounded Foundry calls, recover cost in the subscription** | Simpler quotas. | Rejected. One large import can burn a month of margin. Caps, a per-import Luna cap, and refunds on provider failure are required. |
| **E. One shared bucket for Luna or web search** | One number for the user to understand. | Rejected. No-web Luna and web search have different cost and product jobs. The user chooses one meter or the other for a selected merchant. A web-search run does not also spend a Luna credit. |
| **F. Auto-run no-web Luna on every unmatched merchant by default** | Fewer clicks after upload. | Rejected as the default. A first import can spend the month’s cap before the user looks at the preview. Auto-suggest is allowed only as an opt-in toggle, default off. |
| **G. Multi-select only; no auto-suggest toggle** | Strictest user control of quota. | Rejected as the only trigger. Multi-select stays available. Users who want Luna on all leftovers may turn the toggle on. |
| **H. Rules first, Luna suggest-only, human confirm, monthly cap, multi-select plus default-off auto Luna** | Keeps AI as enrichment, not the pipeline. Caps the real cost risk in D. | **Chosen.** Review UI is required. Free Luna has no web tool. For a selected merchant the user chooses Luna or web search. Web search spends its own credit meter in ADR 0008. Proposed figures: monthly Luna **250**, per-import Luna **50**. |

## Consequences

- Review UI is required for AI rows (accept / edit / skip) and for manual maps.
- Preview UI needs merchant multi-select, a choice between no-web Luna and web search, a default-off Luna auto-suggest toggle with an enable warning, and visible remaining Luna and web-search quotas.
- Learning updates keyword→payee maps **only after** explicit confirm.
- Product can demo AI-103 (plugins, grounding, HITL, telemetry) without making AI the pipeline.
- Quota meters live in Postgres. Web-search cost uses Foundry `num_requests`. Logging must not store memos, tokens, or raw prompts ([ARD](../ard.md)).
