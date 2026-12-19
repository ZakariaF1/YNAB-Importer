# ADR 0008 — Foundry gpt-6-luna; free Luna without web; paid merchant web search

**Status:** Accepted (model, free/paid AI split, and delivery); **Proposed** for exact free Luna cap *N* and paid web-search credit price  
**Date:** 2026-12-19 (Europe/Bucharest)

## Context

[ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md) locked Foundry + Semantic Kernel. The 2026-12-05 docs named **gpt-4o-mini**. That model is now deprecated on Foundry; Microsoft lists **gpt-6-luna** (`2026-09-22`) as GA and as a Global/Data Zone replacement.

The private agent researches merchants with Luna + OpenAI `web_search`, registry scrape, and email review. The public product must not copy that operating model.

The free product is the Romanian-bank → YNAB bridge. Users may start with zero memo→payee rules, map leftovers, and teach the matcher. Paid work is merchant web search so the user does not research unmatched merchants by hand.

## Decision

1. Production model: Foundry **`gpt-6-luna`** via Semantic Kernel. Not OpenAI.com as the primary host.
2. **Free AI:** Luna suggest for unmatched rows, **no web-search tool**, hard monthly cap *N* (Proposed). Deterministic match and manual mapping remain available when the cap is hit.
3. **Paid AI:** user multi-selects unmatched merchants and generates an **in-app web-search report** using Foundry `web_search`. Charge per unique merchant. User applies or edits payees onto preview rows. Human confirm still required. Not email.
4. Stay out: Foundry file-search RAG, lista-firme / listafirme scrape, scheduled or email-delivered merchant research.
5. Spike before build: confirm `gpt-6-luna` + `web_search` on the project Foundry deployment.

This ADR amends the model named in ADR 0002 and the AI surface in [ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md). Commercial phasing is in [ADR 0007](0007-pricing-trial-and-stripe-phasing.md).

## Consequences

- Free and paid share one Foundry Luna deployment; the web tool is entitlement-gated.
- Review UI is required for AI and web-search rows.
- AI-103 demo: free path shows Luna + payee grounding + confirm; paid path shows web search when that phase ships.
- Exact *N* and credit price stay Proposed until pricing freeze.
