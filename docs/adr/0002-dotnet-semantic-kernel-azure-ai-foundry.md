# ADR 0002 — .NET + Semantic Kernel + Azure AI Foundry

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest); model named 2026-12-19 in [ADR 0008](0008-foundry-luna-free-paid-web-search.md)

## Context

The product must be both a usable importer and credible **AI-103 / Azure AI** evidence: plugins, grounding, human-in-the-loop, observability. Parsing and YNAB HTTP must remain ordinary deterministic services; SK must not own spreadsheet parsing or auth.

## Decision

- Application stack: **.NET** (ASP.NET API + chosen UI host).
- In-app AI orchestration: **Semantic Kernel** (plugins / lightweight payee agent).
- Model hosting and governance: **Azure AI Foundry** (not raw chat-only / ad-hoc OpenAI keys as the primary path).
- Production model: Foundry **`gpt-6-luna`** ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). The 2026-12-05 `gpt-4o-mini` name is superseded.
- Domain transforms stay framework-agnostic behind ports; SK calls them as plugins where appropriate.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Node/TypeScript web + Azure OpenAI** | Fastest reuse of the private agent’s TypeScript transforms, parsers, and payee maps. | Rejected as the application stack. Certificate motive and Azure-native hosting favor .NET + SK + Foundry. Domain knowledge still ports; the runtime does not have to stay TypeScript. |
| **B. .NET + Semantic Kernel + Azure AI Foundry** | Strongest certificate narrative: plugins, grounding, HITL, observability. Azure-native hosting. | **Chosen.** Parsing, YNAB HTTP, and auth stay ordinary deterministic services. Ad-hoc OpenAI keys are not the primary model path. Model name is locked in ADR 0008. |

## Consequences

- Port or reimplement transform logic in .NET (or shared contracts); do not force SK into XLS parse, YNAB HTTP, or auth.
- Foundry usage is a real COGS line — pair with hard AI quotas ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- AI-103 demo path: Foundry `gpt-6-luna` + SK plugin + human confirm + telemetry. Free calls omit web search; paid merchant reports enable Foundry `web_search`.
