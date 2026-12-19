# ADR 0007 — Pricing / free-paid direction and Stripe phasing

**Status:** Accepted (commercial *direction* and phasing); **Proposed** (exact EUR prices, free Luna cap, and web-search credit price)  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Early scale is tens of users. Pure usage-only AI billing is poor UX for a monthly utility. The free product is the statement → YNAB bridge plus a learned matcher. Free AI is capped Foundry Luna with no web tool. Paid saves research time with merchant web search ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). Billing provider can wait until entitlements exist.

The 2026-12-05 “short trial → paid personal including AI suggestions” sketch is superseded as the commercial *shape*. Exact prices remain Proposed.

## Decision

### Accepted

- **Monetization shape:** **free** import bridge + matcher + limited Luna suggests with **no web**; **paid** adds merchant web search.
- **v1:** logical multi-tenant + hard AI caps; **allowlist/waitlist** OK — **no** requirement to ship Stripe in v1.
- **v1.1:** **Stripe** Checkout + Customer Portal; webhook-driven entitlements; optional web-search top-up SKU.
- Reject for v1: BYOK as primary path; 2–3 month free trial of paid web search as default; pure usage-only pricing; per-Azure-tenant billing isolation.

### Proposed (not frozen — do not treat as final)

| Item | Proposed value |
| --- | --- |
| Free | €0; import + matcher + limited Luna suggests / month, **no web** (*N* TBD) |
| Paid | Price TBD (prior ~€4.90 / month sketch is a recommendation, not a lock); includes web-search credits per unique merchant |
| Optional top-up (v1.1) | Extra merchant searches; expires end of next cycle |

## Consequences

- Product and FinOps share meter tables for Luna suggests and web-search credits.
- Marketing may say “from a few euros” only after freeze; docs must label TBD figures as Proposed.
- Entitlement checks land in v1 as quota counters even before Stripe.
