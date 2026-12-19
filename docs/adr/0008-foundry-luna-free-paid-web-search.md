# ADR 0008 — Foundry gpt-6-luna; free Luna without web; paid merchant web search

**Status:** Accepted (model, free/paid AI split, and delivery); **Proposed** for free Luna cap **50** unique merchants / month and paid web-search credit price  
**Date:** 2026-12-19 (Europe/Bucharest)

## Context

[ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md) locked Foundry + Microsoft Agent Framework. The 2026-12-05 docs named **gpt-4o-mini**. That model is now deprecated on Foundry; Microsoft lists **gpt-6-luna** (`2026-09-22`) as GA and as a Global/Data Zone replacement.

The private agent researches merchants with Luna + OpenAI `web_search`, registry scrape, and email review. The public product must not copy that operating model.

The free product is the Romanian-bank → YNAB bridge. Users may start with zero memo→payee rules, map leftovers, and teach the matcher. Paid work is merchant web search so the user does not research unmatched merchants by hand.

## Decision

1. Production model: Foundry **`gpt-6-luna`** via Microsoft Agent Framework. Not OpenAI.com as the primary host.
2. **Free AI:** Luna suggest for unmatched merchants, **no web-search tool**, hard monthly cap Proposed **50 unique merchants**. Deterministic match and manual mapping remain available when the cap is hit. Trigger is multi-select, or auto-suggest Luna with the toggle **off by default** ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
3. **Paid AI (v1):** user multi-selects unmatched merchants and generates an **in-app web-search report** using Foundry `web_search`, which Microsoft documents as powered by Web IQ. Charge per unique merchant. User applies or edits payees onto preview rows. Human confirm still required. Not email. Web search is never auto-run. Paid users still have the no-web Luna path. Direct Web IQ APIs (Browse, Auto, News, Images) are not a second v1 search path. Until Stripe in v1.1, paid web search is an allowlist entitlement with an in-app credit counter.
4. Stay out: Foundry file-search RAG, lista-firme / listafirme scrape, scheduled or email-delivered merchant research, automatic web search on unmatched rows.
5. Spike before build: confirm `gpt-6-luna` + `web_search` on the project Foundry deployment.

This ADR amends the model named in ADR 0002 and the AI surface in [ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md). Commercial phasing is in [ADR 0007](0007-pricing-trial-and-stripe-phasing.md).

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Keep Foundry `gpt-4o-mini`** | That was the 2026-12-05 model name. | Rejected. The model is deprecated on Foundry. Microsoft lists `gpt-6-luna` (`2026-09-22`) as GA and as a replacement. |
| **B. Host Luna on OpenAI.com as the production path** | The private agent already calls OpenAI Luna + `web_search`. | Rejected. Production hosting is Foundry + Microsoft Agent Framework ([ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md)). OpenAI.com is not the primary host. |
| **C. Free users get no Luna; matcher + manual map only** | Cheapest free tier. Users research or remember merchants themselves. | Rejected as the full free cut. Limited raw Luna suggests, with no web tool, stay on free. Manual map remains available when the cap is hit. |
| **D. Free Luna with web search** | One model path for everyone; better first-import suggestions. | Rejected. Web search is the paid time-saver. Free keeps capped Luna with **no** web tool. |
| **E. Auto-run web search on every unmatched row** | Users would not have to select merchants. | Rejected. Search spend and memo egress would scale with import size. Paid web search stays multi-select and user-initiated. The default-off auto toggle in ADR 0005 runs **no-web Luna only**. |
| **F. Copy the personal agent: registry scrape, scheduled research, email review** | That flow already resolves unknown merchants. | Rejected for the public web app. No lista-firme / listafirme scrape, no scheduled merchant job, no email HMAC review. Results stay in the importer UI. |
| **G. Foundry file-search RAG over a merchant corpus** | Would ground merchant identity without live web search. | Rejected for v1. Merchant identity is public web lookup plus the user’s YNAB payee list. No file-search RAG. |
| **H. Direct Web IQ APIs instead of, or in addition to, Foundry `web_search`** | More control over query, citations, Browse, or Auto. | Rejected as a second v1 path. Foundry `web_search` is already Web IQ. A second Web IQ resource adds an AppID, key, and meter. Calling both would bill search twice. Browse or Auto can be revisited only if the spike shows `web_search` cannot return usable merchant citations. |
| **I. Foundry Luna; free no web; paid user-initiated web search in-app** | One Foundry deployment; web tool entitlement-gated. Paid search uses Foundry `web_search` (Web IQ). | **Chosen.** Human confirm still required. Spike Foundry Luna + `web_search` before build. Proposed free Luna cap is **50** unique merchants / month. Credit price stays Proposed. |

## Consequences

- Free and paid share one Foundry Luna deployment; the web tool is entitlement-gated.
- Review UI is required for AI and web-search rows.
- AI-103 demo: free path shows Luna + payee grounding + confirm; paid path shows web search. Both ship in v1.
- v1 paid web search does not wait for Stripe. Credits are an in-app counter until v1.1.
- Proposed free Luna cap **50** and credit price stay Proposed until pricing freeze.
