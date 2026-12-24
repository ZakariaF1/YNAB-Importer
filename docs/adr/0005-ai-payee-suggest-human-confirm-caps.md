# ADR 0005 — AI payee suggest with human confirm and hard Luna caps

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19; quota figures and high-only prefill frozen 2026-12-19

## Context

Bank memos rarely match YNAB payees. AI can suggest payees for unknowns, but auto-writing LLM output to a user’s budget is unsafe, and unbounded Foundry calls destroy margin. Users may start with zero learned rules and map leftovers by hand.

A first import can leave many unmatched merchants. Luna must stay capped, and the user must choose when those calls run. For selected merchants the user may choose no-web Luna or web search. Web search is a separate meter ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).

A new user may use only part of a large first allowance. Cutting a leftover such as **150** down to **50** at the next month would discard credits already granted.

## Decision

1. **Match order:** exact/fuzzy match to the user’s **saved YNAB payees** (and learned rules) first — **no AI cost**. A learned rule matches when the memo contains the saved merchant string, ignoring case.
2. **Unknowns (no-web Luna):** Foundry **gpt-6-luna** via Microsoft Agent Framework **suggest-only**, **no web-search tool**; suggestions grounded on the user’s payee list. The user may select merchants and spend the Luna balance, or leave automatic Luna off and map leftovers by hand ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Every user keeps this no-web Luna path.
3. **Unknowns (web search):** the same Foundry **gpt-6-luna** deployment, with Foundry `web_search` enabled. The user selects the merchants. Still suggest-only from the user’s payee list; still human confirm. Web search is never auto-run. Choosing web search spends the web-search credit meter only. Until Stripe those credits are a one-time allowance, not a checkout. The Luna batch size does not apply.
4. **Human confirm:** no auto-commit of AI suggestions to YNAB in v1. The automatic toggle starts one no-web Luna batch. It does not approve the import. Review is required before commit even when the user maps by hand. A prefilled payee is still a suggestion.
5. **Luna balance (Accepted):** a new account starts with **200** unique unmatched merchant credits, no web tool. Unused Luna credits carry into the next month. While the balance is **50 or more**, a new month neither adds credits nor cuts the balance down to **50**. When a new month starts and the balance is **below 50**, the balance is set to **50**. After that first top-up, later months refill to **50**. Unused credits from that standing **50** do not stack. Soft warn when the remaining balance is low; hard block at **0**. Server-enforced. When the balance is **0**, the user maps by hand or uses a remaining web-search credit. Paid € stays open in [ADR 0007](0007-pricing-trial-and-stripe-phasing.md).
6. **UI trigger (Accepted):** after match, the preview shows unmatched merchants.
   - Automatic Luna suggest off: the user selects merchants and requests **Luna searches**, which spend the Luna balance, or selects merchants and requests **Web searches**, which spend web-search credits. Both calls use `gpt-6-luna`.
   - Automatic Luna suggest on: one no-web Luna batch runs, then stops. Leftover unmatched merchants return to the two manual actions.
   - The user may also map by hand.
   - The automatic Luna toggle is **off by default**. Turning it on shows a warning: Luna runs with no web search, it spends the Luna balance, and this request can use up to the current batch size or the remaining balance, whichever is smaller.
7. **Luna batch (Accepted):** one Luna request, manual or automatic, sends at most the user’s batch size. Default **10**. The user may set **10** to **50**. The setting is saved per user. One request uses the smallest of the batch size, the remaining Luna balance, and the merchants in that request. After the batch, leftover unmatched merchants stay on the preview.
8. **Review row (Accepted):** each suggested row shows the original bank memo, the AI result, an editable merchant string, and an editable payee dropdown from the user’s YNAB payees. The original memo stays visible so the user can map a transfer between their own accounts, or a transaction from a family member, to the right payee ([ADR 0009](0009-v1-deterministic-redaction-not-language-pii.md)).
   - Confidence is `high`, `medium`, or `low`. Prefill the payee dropdown only when confidence is `high`. `medium`, `low`, or no usable suggestion leaves the dropdown empty and requires a payee before commit. A prefilled payee still needs Approve, Edit, or One-off.
   - The merchant string is prefilled and editable. It must appear in that row’s memo. A very short string such as `SRL` or `POS` warns, because it can match unrelated merchants. The memo highlights the included string.
   - **Approve suggestion** uses the payee on the row and saves the merchant string and payee to `payee_rules`.
   - **Edit suggestion** changes the payee. Approving the edited payee saves that rule.
   - **One-off only** uses the payee on this import and does not save the merchant map.
   - Several rows of the same merchant in one import may share one approve and save the rule once. A one-off stays on the rows marked one-off.
   - A row with no payee cannot be written to YNAB.
9. Meter each Foundry / Agent Framework suggest call in Postgres with `user_id`, `import_job_id`, `ai_run_id`, tokens, latency, outcome, and whether the web tool was enabled. A web-search run also stores `tool_usage.web_search.num_requests`. App Insights traces the call. Postgres remains the quota record. Failed provider errors should not consume quota (or refund on failure). Log redaction and retention live in the [ARD](../ard.md).
10. Count **1** against the Luna balance when a no-web suggest runs for one **unique unmatched merchant**, whether the user selected it or the automatic Luna toggle requested it. Several rows of the same merchant in one import count once. Exact/fuzzy/rule matches count **0**. A web-search report for that merchant spends the web-search credit meter only. The two meters are separate.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. No AI: matcher + manual map only** | Safest and cheapest. Users can research merchants themselves and teach the matcher. | Rejected as the only free AI surface. The user locked limited raw Luna suggests on free, without the web tool. Manual map remains available. |
| **B. AI-first matching before rules/fuzzy** | Could “just ask the model” for every row. | Rejected. Exact/fuzzy/rule match is free and auditable. AI is for leftovers only. |
| **C. Auto-commit high-confidence AI suggestions to YNAB** | Faster import, less review UI. | Rejected for v1. A prefilled payee still needs Approve, Edit, or One-off. Writing model output into a budget without confirm is unsafe. |
| **D. Unbounded Foundry calls, recover cost in the subscription** | Simpler quotas. | Rejected. One large import can burn the Luna balance. The starting balance, batch size, and refunds on provider failure are required. |
| **E. One shared bucket for Luna or web search** | One number for the user to understand. | Rejected. No-web Luna and web search have different cost and product jobs. The user chooses one meter or the other for a selected merchant. A web-search run does not also spend a Luna credit. |
| **F. Auto-run no-web Luna on every unmatched merchant by default** | Fewer clicks after upload. | Rejected as the default. A first import can spend the balance before the user looks at the preview. Automatic Luna suggest is allowed only as an opt-in toggle, default off, and it stops after one batch. |
| **G. Multi-select only; no automatic Luna toggle** | Strictest user control of quota. | Rejected as the only trigger. Selected-merchant Luna searches stay available and spend the Luna balance. Users who want Luna on leftovers may turn the toggle on. |
| **H. Fixed 250 Luna credits every month, unused expire** | Simple monthly cap. | Rejected. A first import can need a larger allowance, and a later month does not need 250 once rules exist. Unused first credits should carry forward. |
| **I. Reset a leftover balance down to 50 at the next month** | Moves every user onto the standing cap quickly. | Rejected. A user who still has 150 would lose credits already granted. |
| **J. Fixed Luna batch of 50, or a batch setting that also limits web search** | One request size for every AI action. | Rejected. The default batch stays 10 so one click cannot spend a large share of the balance. The user may raise it to 50. Web search stays select-only and uses its own credit meter. |
| **K. Rules first, Luna suggest-only, human confirm, carried Luna balance, batch size, multi-select plus default-off automatic Luna** | Keeps AI as enrichment, not the pipeline. Caps the real cost risk in D. | **Chosen.** Review UI is required. Free Luna has no web tool. For a selected merchant the user chooses Luna or web search. Web search spends its own credit meter in ADR 0008. Frozen figures: starting Luna balance **200**, standing refill **50**, batch default **10** and range **10–50**. |
| **L. Prefill the payee on high or medium confidence** | Fewer empty dropdowns on a first import. | Rejected. Only `high` prefills. Medium is not sure enough to fill a budget payee, even though the user can still approve. |
| **M. Prefill only when confidence is high** | Matches the earlier review rule: high confidence fills the dropdown; anything lower stays empty and required. | **Chosen.** Prefill is a suggestion. Approve, Edit, or One-off is still required. |

## Consequences

- Review UI is required for AI rows and for manual maps. Each suggested row offers Approve, Edit, and One-off only.
- Preview UI needs merchant multi-select, Luna searches, Web searches, a default-off automatic Luna toggle with an enable warning, a saved batch size, and visible remaining Luna and web-search credits. Both search actions use `gpt-6-luna`.
- Learning updates the merchant string→payee map **only after** Approve. One-off does not update the map.
- Product can demo AI-103 (plugins, grounding, HITL, telemetry) without making AI the pipeline.
- Quota meters live in Postgres. Web-search cost uses Foundry `num_requests`. Logging must not store memos, tokens, or raw prompts ([ARD](../ard.md)).
