# ADR 0003 — Azure-only hosting

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Stack choice ([ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md)) and AI-103 narrative align with Azure. A forever-$0 cloud constraint conflicts with Azure OpenAI/Foundry (paid beyond small credits) and App Service free-tier limits.

## Decision

- Host the public app **only on Azure** for v1.
- Prefer **free/low-cost SKUs** for the first personal/prod-lite deploy. The first-deploy SKU is Container Apps consumption, accepted for now in [ADR 0010](0010-poc-container-apps-and-cogs.md).
- Operator billing: use the **existing Azure subscription / Foundry credits**; isolate the app in its own **resource group + Foundry project** with budget alerts. Tag each resource with the app name. Separate subscription only if/when public traffic or team billing needs isolation. The Azure bill is the operator’s app cost. It cannot name the importer user. Per-user usage stays in Postgres ([ADR 0004](0004-logical-multi-tenancy.md), [ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)).
- Accept that Azure OpenAI/Foundry is **not** free forever; control spend with quotas, not by leaving Azure.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Non-Azure PaaS (Railway, Fly, and similar)** | Often cheaper or simpler for a first public URL. | Rejected for v1. Hosting must stay on the same cloud as Foundry, Key Vault, and the AI-103 demo. |
| **B. $0-forever cloud, leave Azure to avoid Foundry bills** | Keeps operator spend at zero. | Rejected. Foundry is paid beyond small credits. Spend is controlled with quotas and cheap SKUs, not by abandoning the locked AI host. If a hard $0-forever requirement appears, this ADR must be revisited. |
| **C. New Azure subscription from day one** | Isolates public-app billing immediately. | Rejected for the first deploy. The operator already has a subscription and Foundry credits. Isolation is a resource group + Foundry project + budget alerts until public traffic or team billing needs a separate subscription. |
| **D. Azure-only on the existing subscription, cheap SKUs** | Matches stack, certificate story, and early scale. | **Chosen.** Azure-only for v1, with cost control via SKU choice and AI quotas. |

## Consequences

- The first deploy scales to zero on Container Apps. Cold start after the idle cooldown is acceptable for the proof of concept ([ADR 0010](0010-poc-container-apps-and-cogs.md)).
- If a hard “$0 forever” requirement appears, revisit this ADR; Azure-only would be the wrong constraint.
- Non-Azure PaaS (Railway, Fly, etc.) is out of scope for v1 hosting.
