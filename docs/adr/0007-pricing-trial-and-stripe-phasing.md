# ADR 0007 — Pricing / free-paid direction and Stripe phasing

**Status:** Accepted (commercial *direction* and phasing); **Proposed** (exact EUR prices, free Luna cap **50**, and web-search credit price)  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Early scale is tens of users. Pure usage-only AI billing is poor UX for a monthly utility. The free product is the statement → YNAB bridge plus a learned matcher. Free AI is capped Foundry Luna with no web tool. Paid saves research time with merchant web search ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Billing provider can wait until entitlements exist.

The 2026-12-05 “short trial → paid personal including AI suggestions” sketch is superseded as the commercial *shape*. Exact prices remain Proposed. The Proposed free Luna allowance is **50 unique unmatched merchants / month**, no web.

## Decision

### Accepted

- **Monetization shape:** **free** import bridge + matcher + limited Luna suggests with **no web**; **paid** adds merchant web search.
- Free and paid users both keep the no-web Luna path. Paid web search is an extra meter, not a replacement.
- Luna requests are user-triggered: multi-select unmatched merchants, or an auto-suggest toggle that is **off by default** ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- **v1:** logical multi-tenant + hard AI caps; free Luna and paid web search both ship. **Allowlist/waitlist** OK — **no** requirement to ship Stripe in v1. Paid web-search access is an in-app credit counter until Stripe.
- **v1.1:** **Stripe** Checkout + Customer Portal; webhook-driven entitlements; optional web-search top-up SKU.
- Reject for v1: BYOK as primary path; 2–3 month free trial of paid web search as default; pure usage-only pricing; per-Azure-tenant billing isolation.

### Proposed (not frozen — do not treat as final)

| Item | Proposed value |
| --- | --- |
| Free | €0; import + matcher + **50 unique unmatched merchants / month** of Luna suggest, **no web** |
| Paid | Price TBD (prior ~€4.90 / month sketch is a recommendation, not a lock); includes web-search credits per unique merchant; still includes the no-web Luna path |
| Optional top-up (v1.1) | Extra merchant searches; expires end of next cycle |

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Short trial, then a paid personal plan that includes AI suggestions** | The 2026-12-05 commercial sketch. Simple “try then pay.” | Rejected as the commercial *shape*. The free product is the import bridge + matcher. Luna without web stays on free under a monthly cap. Paid extras are web search, not “AI at all.” |
| **B. BYOK (user brings an OpenAI key)** | Power users pay their own model bill. | Rejected as the primary v1 path. It weakens the “you run Foundry” AI-103 story and adds support load. |
| **C. 2–3 month free trial of paid web search** | Lets users feel the paid research feature. | Rejected as the default. Search burn is high and conversion pressure is weak. |
| **D. Pure usage-only / raw token billing** | Aligns revenue with Foundry COGS. | Rejected. This is a monthly utility, not a daily API. Users should not have to budget tokens. |
| **E. Stripe required in v1** | Real checkout from the first public deploy. | Rejected for v1. Entitlements and allowlist/waitlist can ship first. Stripe Checkout + portal is v1.1. |
| **F. Per-Azure-tenant billing isolation** | Each customer’s cloud bill is separate. | Rejected. That is enterprise isolation, not this consumer importer. See [ADR 0004](0004-logical-multi-tenancy.md). |
| **G. One shared ~50 merchant-request bucket for Luna or web search** | One quota number. | Rejected. Free Luna (no web) and paid web search stay separate meters. |
| **H. Free bridge + capped Luna no web; paid web search; Stripe in v1.1** | Matches the free gap YNAB leaves and sells research time as the paid extra. | **Chosen.** Proposed free Luna cap is **50** unique merchants / month. Exact € and credit price stay Proposed until freeze. |

## Consequences

- Product and FinOps share Postgres meter tables for Luna suggests and web-search credits. A paid merchant credit is one unique merchant. Azure web-search cost follows `tool_usage.web_search.num_requests`.
- Marketing may say “from a few euros” only after freeze; docs must label TBD figures as Proposed, including the free Luna **50**.
- Entitlement checks land in v1 as quota counters even before Stripe.
