# ADR 0002 — .NET + Microsoft Agent Framework + Azure AI Foundry

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest); model named 2026-12-19 in [ADR 0008](0008-foundry-luna-free-paid-web-search.md); orchestration SDK amended 2026-12-19 from Semantic Kernel to Microsoft Agent Framework; agent host clarified 2026-12-19

## Context

The product must be both a usable importer and credible **AI-103 / Azure AI** evidence: plugins, grounding, human-in-the-loop, observability. Parsing and YNAB HTTP must remain ordinary deterministic services; the agent SDK must not own spreadsheet parsing or auth.

The 2026-12-05 lock named **Semantic Kernel**. There is still no application code. The current AI-103 path teaches **Microsoft Agent Framework** as the SDK for Foundry agents. Microsoft documents Agent Framework as the successor to Semantic Kernel. Agent Framework reached 1.0 in April 2026. Semantic Kernel 1.x remains maintained for fixes; new agent features land on Agent Framework.

## Decision

- Application stack: **.NET** (ASP.NET API + **Angular** UI). Sign-in and YNAB OAuth are in [ADR 0013](0013-entra-external-id-and-ynab-oauth.md).
- In-app AI orchestration: **Microsoft Agent Framework** (custom tools / lightweight payee agent). Semantic Kernel is superseded for this greenfield app.
- Agent host: the **ASP.NET importer API**. Agent Framework is a .NET library. Instructions, tool choice, and tool implementations live in that application code. The code is edited in an editor such as VS Code. Production runs the deployed API.
- Model hosting and governance: **Azure AI Foundry** (not raw chat-only / ad-hoc OpenAI keys as the primary path).
- Production model: deploy Foundry **`gpt-6-luna`** ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)). The 2026-12-05 `gpt-4o-mini` name is superseded. Foundry hosts the model and, when the user chooses web search, `web_search`. The API calls that deployment.
- Traces: export Agent Framework telemetry to the **Azure Application Insights** resource connected to the Foundry project. Foundry Observability and the playground read that resource. Playground traces are for spike and test runs. Production user calls appear there only after the API exports them. Logging rules stay in the [ARD](../ard.md).
- Domain transforms stay framework-agnostic behind ports; Agent Framework calls them as tools where appropriate.
- Merchant web search stays Foundry `web_search`, which Microsoft documents as powered by Web IQ. Direct Web IQ APIs are not a second v1 search path ([ADR 0008](0008-foundry-luna-free-paid-web-search.md)).

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Node/TypeScript web + Azure OpenAI** | Fastest reuse of the private agent’s TypeScript transforms, parsers, and payee maps. | Rejected as the application stack. Certificate motive and Azure-native hosting favor .NET + Foundry. Domain knowledge still ports; the runtime does not have to stay TypeScript. |
| **B. .NET + Semantic Kernel + Azure AI Foundry** | The 2026-12-05 certificate narrative: plugins, grounding, HITL, observability. | Rejected as the remaining SDK. No app code exists yet. Agent Framework is the successor SDK and the one the current AI-103 path teaches. Staying on SK would start a greenfield app on the older API. |
| **C. Foundry prompt agent as the product runtime** | Create the agent in Foundry, set instructions and tools there, test it in the playground, and get server-side traces with little app code. | Rejected as the production host. The payee agent must call this user’s YNAB payee cache, enforce that user’s Luna and web-search quotas, and stop for human confirm in the importer UI. Those controls stay in the ASP.NET API. A portal prompt agent does not own tenant data or import jobs. Playground remains useful for the spike. |
| **D. Foundry hosted agent** | Package Agent Framework code and let Foundry host, scale, and trace it. | Rejected for v1. It adds a second runtime beside the importer API. Quotas, YNAB tools, and confirm still have to be enforced by our application. One API host is enough for the first deploy. |
| **E. VS Code or the Foundry Toolkit as the production host** | Local agent runs and local traces are convenient while writing code. | Rejected. VS Code and the Foundry Toolkit are development tools. They do not serve signed-in users, store tenant quotas, or run the import job. |
| **F. .NET + Microsoft Agent Framework in the ASP.NET API + Foundry `gpt-6-luna`** | Same certificate story, current SDK, custom tools such as `SearchPayees`. Foundry hosts the model. The API owns instructions, tools, quotas, and confirm. Traces go to the project’s Application Insights resource, which Foundry Observability can display. | **Chosen.** Parsing, YNAB HTTP, and auth stay ordinary deterministic services. Ad-hoc OpenAI keys are not the primary model path. Model name is locked in ADR 0008. |

## Consequences

- Port or reimplement transform logic in .NET (or shared contracts); do not force Agent Framework into spreadsheet parse, YNAB HTTP, or auth.
- Foundry usage is a real COGS line — pair with hard AI quotas ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- AI-103 demo path: Foundry `gpt-6-luna` + Agent Framework tool + human confirm + telemetry. Luna calls omit web search; user-chosen merchant reports enable Foundry `web_search`.
- Deploy `gpt-6-luna` in the Foundry project. Put agent instructions and tool usage in the importer code. The deployed ASP.NET API runs that code.
- Spike before build: Agent Framework + Foundry `gpt-6-luna`, and Luna + `web_search`, against a fixture statement and sandbox YNAB. Confirm the .NET API exports traces to the Foundry project’s Application Insights resource, and that Foundry Observability shows them with content recording off.
