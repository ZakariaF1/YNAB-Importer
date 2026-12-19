# ADR 0008 — Foundry gpt-6-luna for no-web suggest and merchant web search

**Status:** Accepted (model, Luna/web-search split, and delivery); **Proposed** for Luna starting balance **200**, standing refill **50**, Luna batch **10–50**, one-time web-search credits **10**, and later paid credit price  
**Date:** 2026-12-19 (Europe/Bucharest)

## Context

[ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md) locked Foundry + Microsoft Agent Framework. The 2026-12-05 docs named **gpt-4o-mini**. That model is now deprecated on Foundry; Microsoft lists **gpt-6-luna** (`2026-09-22`) as GA and as a Global/Data Zone replacement.

The private agent researches merchants with Luna + OpenAI `web_search`, registry scrape, and email review. The public product must not copy that operating model.

The free product is the Romanian-bank → YNAB bridge. Users may start with zero memo→payee rules, map leftovers, and teach the matcher. Merchant web search saves research time. Until Stripe, each allowlisted user may spend either the Luna balance or a one-time web-search allowance. After Stripe, paid adds further web-search credits.

## Decision

1. Production model: Foundry **`gpt-6-luna`** via Microsoft Agent Framework. Not OpenAI.com as the primary host.
2. **No-web Luna:** `gpt-6-luna` suggest for unmatched merchants, **no web-search tool**. Proposed starting balance **200** unique merchants. Unused credits carry forward. Proposed standing refill **50**. Proposed batch default **10**, range **10–50**. The user may spend this balance by selecting merchants. Deterministic match and manual mapping remain available when the balance is **0**. Trigger is selected merchants, or automatic Luna with the toggle **off by default**. Enabling that toggle warns the user and runs one batch only ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
3. **Web search (v1):** the user selects unmatched merchants and may choose an **in-app web-search report**. The report uses the same `gpt-6-luna` deployment with Foundry `web_search`, which Microsoft documents as powered by Web IQ. Count per unique merchant. The Luna batch size does not apply. User reviews payees on preview rows with Approve, Edit, or One-off. Human confirm still required. Not email. Web search is never auto-run. Choosing web search spends the web-search credit meter only. Direct Web IQ APIs (Browse, Auto, News, Images) are not a second v1 search path. Until Stripe in v1.1, each allowlisted user gets a Proposed **one-time 10** web-search credits. Those credits are not a paid checkout. After those credits are used, web search stops and no-web Luna plus manual mapping continue.
4. Stay out: Foundry file-search RAG, lista-firme / listafirme scrape, scheduled or email-delivered merchant research, automatic web search on unmatched rows.
5. Spike before build: confirm `gpt-6-luna` + `web_search` on the project Foundry deployment.

This ADR amends the model named in ADR 0002 and the AI surface in [ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md). Commercial phasing is in [ADR 0007](0007-pricing-trial-and-stripe-phasing.md).

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Keep Foundry `gpt-4o-mini`** | That was the 2026-12-05 model name. | Rejected. The model is deprecated on Foundry. Microsoft lists `gpt-6-luna` (`2026-09-22`) as GA and as a replacement. |
| **B. Host Luna on OpenAI.com as the production path** | The private agent already calls OpenAI Luna + `web_search`. | Rejected. Production hosting is Foundry + Microsoft Agent Framework ([ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md)). OpenAI.com is not the primary host. |
| **C. Free users get no Luna; matcher + manual map only** | Cheapest free tier. Users research or remember merchants themselves. | Rejected as the full free cut. Limited raw Luna suggests, with no web tool, stay on free. Manual map remains available when the cap is hit. |
| **D. Enable web search on every Luna call** | One model path for everyone; better first-import suggestions. | Rejected. Both actions already call `gpt-6-luna`. A Luna-balance call has **no** web tool. Web search is a separate meter. Putting search on every Luna call would spend search cost on the no-web balance. |
| **E. Auto-run web search on every unmatched row** | Users would not have to select merchants. | Rejected. Search spend and memo egress would scale with import size. In v1, web search stays select-only and user-initiated. The default-off automatic toggle in ADR 0005 runs **no-web Luna only**. |
| **F. Copy the personal agent: registry scrape, scheduled research, email review** | That flow already resolves unknown merchants. | Rejected for the public web app. No lista-firme / listafirme scrape, no scheduled merchant job, no email HMAC review. Results stay in the importer UI. |
| **G. Foundry file-search RAG over a merchant corpus** | Would ground merchant identity without live web search. | Rejected for v1. Merchant identity is public web lookup plus the user’s YNAB payee list. No file-search RAG. |
| **H. Direct Web IQ APIs instead of, or in addition to, Foundry `web_search`** | More control over query, citations, Browse, or Auto. | Rejected as a second v1 path. Foundry `web_search` is already Web IQ. A second Web IQ resource adds an AppID, key, and meter. Calling both would bill search twice. Browse or Auto can be revisited only if the spike shows `web_search` cannot return usable merchant citations. |
| **I. Foundry Luna; free no web; user-initiated web search in-app** | One Foundry deployment. For a selected merchant the user chooses Luna or web search. | **Chosen.** Human confirm still required. Spike Foundry Luna + `web_search` before build. Proposed figures: Luna starting balance **200**, standing refill **50**, batch **10–50**; one-time web-search credits **10** until Stripe. |

## Consequences

- Luna and web search share one Foundry Luna deployment. The web tool runs only when the user chooses web search and a web-search credit remains.
- Review UI is required for AI and web-search rows.
- AI-103 demo: both paths call `gpt-6-luna`. The no-web path shows payee grounding + confirm. The web-search path shows Foundry `web_search`. Both ship in v1.
- v1 web search does not wait for Stripe. Until v1.1, each allowlisted user has a Proposed one-time 10 web-search credits. After those credits are used, web search stops.
- Proposed Luna starting balance **200**, standing refill **50**, batch **10–50**, one-time web-search credits **10**, and later paid credit price stay Proposed until pricing freeze.
