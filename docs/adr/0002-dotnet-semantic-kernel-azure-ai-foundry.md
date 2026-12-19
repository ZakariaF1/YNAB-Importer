# ADR 0002 — .NET + Microsoft Agent Framework + Azure AI Foundry

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest); model named 2026-12-19 in [ADR 0008](0008-foundry-luna-free-paid-web-search.md); orchestration SDK amended 2026-12-19 from Semantic Kernel to Microsoft Agent Framework

## Context

The product must be both a usable importer and credible **AI-103 / Azure AI** evidence: plugins, grounding, human-in-the-loop, observability. Parsing and YNAB HTTP must remain ordinary deterministic services; the agent SDK must not own spreadsheet parsing or auth.

The 2026-12-05 lock named **Semantic Kernel**. There is still no application code. The current AI-103 path teaches **Microsoft Agent Framework** as the SDK for Foundry agents. Microsoft documents Agent Framework as the successor to Semantic Kernel. Agent Framework reached 1.0 in April 2026. Semantic Kernel 1.x remains maintained for fixes; new agent features land on Agent Framework.

## Decision

- Application stack: **.NET** (ASP.NET API + chosen UI host).
- In-app AI orchestration: **Microsoft Agent Framework** (custom tools / lightweight payee agent). Semantic Kernel is superseded for this greenfield app.
- Model hosting and governance: **Azure AI Foundry** (not raw chat-only / ad-hoc OpenAI keys as the primary path).
- Production model: Foundry **`gpt-6-luna`** ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). The 2026-12-05 `gpt-4o-mini` name is superseded.
- Domain transforms stay framework-agnostic behind ports; Agent Framework calls them as tools where appropriate.
- Paid merchant search stays Foundry `web_search`, which Microsoft documents as powered by Web IQ. Direct Web IQ APIs are not a second v1 search path ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Node/TypeScript web + Azure OpenAI** | Fastest reuse of the private agent’s TypeScript transforms, parsers, and payee maps. | Rejected as the application stack. Certificate motive and Azure-native hosting favor .NET + Foundry. Domain knowledge still ports; the runtime does not have to stay TypeScript. |
| **B. .NET + Semantic Kernel + Azure AI Foundry** | The 2026-12-05 certificate narrative: plugins, grounding, HITL, observability. | Rejected as the remaining SDK. No app code exists yet. Agent Framework is the successor SDK and the one the current AI-103 path teaches. Staying on SK would start a greenfield app on the older API. |
| **C. Foundry Agent Service as the product runtime** | Managed agents, playground, built-in traces. | Rejected as the production host. Tenant quotas, human confirm, and import jobs stay in the ASP.NET API. Playground is for the spike. |
| **D. .NET + Microsoft Agent Framework + Azure AI Foundry** | Same certificate story, current SDK, custom tools such as `SearchPayees`. | **Chosen.** Parsing, YNAB HTTP, and auth stay ordinary deterministic services. Ad-hoc OpenAI keys are not the primary model path. Model name is locked in ADR 0008. |

## Consequences

- Port or reimplement transform logic in .NET (or shared contracts); do not force Agent Framework into XLS parse, YNAB HTTP, or auth.
- Foundry usage is a real COGS line — pair with hard AI quotas ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- AI-103 demo path: Foundry `gpt-6-luna` + Agent Framework tool + human confirm + telemetry. Free calls omit web search; paid merchant reports enable Foundry `web_search`.
- Spike before build: Agent Framework + Foundry `gpt-6-luna`, and Luna + `web_search`, against a fixture statement and sandbox YNAB.
