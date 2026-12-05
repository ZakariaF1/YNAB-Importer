# ADR 0007 — Pricing / trial direction and Stripe phasing

**Status:** Accepted (commercial *direction* and phasing); **Proposed** (exact EUR prices, trial length, and suggestion quotas)  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Early scale is tens of users. Pure usage-only AI billing is poor UX for a monthly utility; a multi-month free trial risks token burn at low ARPU. Industry pattern for small AI SaaS: **flat plan + included hard quota**. Project recommendation preferred ~€5-class personal pricing over €2–3 so Foundry + App Service do not erase margin. Billing provider can wait until entitlements exist.

## Decision

### Accepted

- **Monetization shape:** short **free trial** → **paid personal** subscription that **includes** a hard monthly AI-suggestion allowance; rule/fuzzy match included in the plan.
- **v1:** logical multi-tenant + hard AI caps; **allowlist/waitlist** OK — **no** requirement to ship Stripe in v1.
- **v1.1:** **Stripe** Checkout + Customer Portal; webhook-driven entitlements; optional AI top-up SKU.
- Reject for v1: BYOK as primary path; 2–3 month free trial as default; pure usage-only pricing; per-Azure-tenant billing isolation.

### Proposed (not frozen — do not treat as final)

From the Project tenancy/pricing recommendation (subject to pricing freeze):

| Item | Proposed value |
| --- | --- |
| Trial | €0 for **14 days** or **3 imports** (whichever first); limited AI (e.g. **50** suggestions) |
| Personal | **~€4.90 / month** with included AI (e.g. **200** suggestions / month) |
| Optional top-up (v1.1) | e.g. €2 for 100 extra suggestions (expires end of next cycle) |

Earlier directional chatter (~€2–3/mo) is **superseded as a target** by the ~€4.90 recommendation for margin reasons; final list price remains **Proposed** until freeze.

## Consequences

- Product and FinOps share one AI meter table.
- Marketing may say “from a few euros” only after freeze; docs must label TBD figures as Proposed.
- Entitlement checks land in v1 as quota counters even before Stripe.
