# ADR 0007 — Pricing / free-paid direction and Stripe phasing

**Status:** Accepted (commercial *direction* and phasing); **Proposed** (exact EUR prices, Luna starting balance **200**, standing refill **50**, Luna batch **10–50**, one-time web-search credits **10**, and later paid credit price)  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Early scale is tens of users. Pure usage-only AI billing is poor UX for a monthly utility. The free product is the statement → YNAB bridge plus a learned matcher. Both AI actions call Foundry `gpt-6-luna`. The Luna balance buys no-web suggest. Web-search credits buy the same model with `web_search` ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Until Stripe, the one-time web-search credits are an allowance, not a paid checkout. After Stripe, paid adds further web-search credits. Billing provider can wait until entitlements exist.

The 2026-12-05 “short trial → paid personal including AI suggestions” sketch is superseded as the commercial *shape*. Exact prices remain Proposed. The Proposed free Luna allowance starts at **200** unique unmatched merchants, no web. Unused Luna credits carry forward. When a new month starts below **50**, the balance is set to **50**, and later months refill to **50**. One Luna request uses the user’s batch size, default **10**, range **10–50**. Until Stripe, each allowlisted user also gets a Proposed **one-time 10** web-search credits.

## Decision

### Accepted

- **Monetization shape:** **free** import bridge + matcher + limited Luna suggests with **no web**. For selected merchants the user may instead spend web-search credits. After Stripe, **paid** adds further web-search credits.
- Every user keeps the no-web Luna path. Selecting merchants can spend either meter. Web search is an extra meter, not a replacement. Choosing web search spends the web-search credit, not also a Luna credit. Both actions call `gpt-6-luna`.
- Luna requests are user-triggered: select unmatched merchants, or an automatic Luna toggle that is **off by default** ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- **v1:** logical multi-tenant + hard AI caps; free Luna and web search both ship. **Allowlist/waitlist** OK — **no** requirement to ship Stripe in v1. Each allowlisted user may spend the no-web Luna balance or the one-time web-search credits. Those meters stay separate.
- **v1.1:** **Stripe** Checkout + Customer Portal; webhook-driven entitlements; optional web-search top-up SKU.
- Reject for v1: BYOK as primary path; 2–3 month uncapped trial of web search; monthly refill of complimentary web-search credits; pure usage-only pricing; per-Azure-tenant billing isolation.

### Proposed (not frozen — do not treat as final)

| Item | Proposed value |
| --- | --- |
| Free Luna | €0; import + matcher + Luna suggest, **no web**. Starting balance **200** unique unmatched merchants. Unused credits carry forward. Standing refill **50** when a new month starts below **50**. Batch default **10**, range **10–50** |
| Pre-Stripe web search | One-time **10** web-search credits per allowlisted user, unique merchant. Not a monthly refill |
| Paid after Stripe | Price TBD (prior ~€4.90 / month sketch is a recommendation, not a lock); includes further web-search credits per unique merchant; still includes the no-web Luna path |
| Optional top-up (v1.1) | Extra merchant searches; expires end of next cycle |

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Short trial, then a paid personal plan that includes AI suggestions** | The 2026-12-05 commercial sketch. Simple “try then pay.” | Rejected as the commercial *shape*. The free product is the import bridge + matcher. Luna without web stays on free under a monthly cap. Paid extras are web search, not “AI at all.” |
| **B. BYOK (user brings an OpenAI key)** | Power users pay their own model bill. | Rejected as the primary v1 path. It weakens the “you run Foundry” AI-103 story and adds support load. |
| **C. 2–3 month free trial of paid web search** | Lets users feel the paid research feature. | Rejected as the default. An uncapped trial burns search spend. The v1 substitute is a one-time credit cap. |
| **C2. Monthly refill of complimentary web-search credits** | Users could keep trying web search every month before Stripe. | Rejected. A monthly refill would make web search a standing free feature. The pre-Stripe allowance is one-time. |
| **D. Pure usage-only / raw token billing** | Aligns revenue with Foundry COGS. | Rejected. This is a monthly utility, not a daily API. Users should not have to budget tokens. |
| **E. Stripe required in v1** | Real checkout from the first public deploy. | Rejected for v1. Entitlements and allowlist/waitlist can ship first. Stripe Checkout + portal is v1.1. |
| **F. Per-Azure-tenant billing isolation** | Each customer’s cloud bill is separate. | Rejected. That is enterprise isolation, not this consumer importer. See [ADR 0004](0004-logical-multi-tenancy.md). |
| **G. One shared merchant-request bucket for Luna or web search** | One quota number. | Rejected. The Luna balance and the web-search credits stay separate meters. The user chooses which meter to spend. |
| **H. Free bridge + capped Luna no web; user-chosen web search; Stripe in v1.1** | Matches the free gap YNAB leaves and sells research time as the paid extra. | **Chosen.** Proposed Luna starting balance is **200**, with a standing refill of **50** and a batch of **10–50**. Until Stripe, Proposed one-time web-search credits are **10**. Exact € and later paid credit price stay Proposed until freeze. |
| **I. Expire unused Luna credits every month, or cut a leftover first balance down to 50** | Simple monthly reset. | Rejected. Unused Luna credits carry forward while the balance is **50 or more**. A leftover such as **150** stays **150** next month. |

## Consequences

- Product and FinOps share Postgres meter tables for Luna suggests and web-search credits. A web-search credit is one unique merchant. Azure web-search cost follows `tool_usage.web_search.num_requests`.
- Marketing may say “from a few euros” only after freeze; docs must label TBD figures as Proposed, including Luna **200** / **50**, batch **10–50**, and the one-time **10** web-search credits.
- Entitlement checks land in v1 as quota counters even before Stripe.
