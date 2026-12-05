# ADR 0003 — Azure-only hosting

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Stack choice ([ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md)) and AI-103 narrative align with Azure. A forever-$0 cloud constraint conflicts with Azure OpenAI/Foundry (paid beyond small credits) and App Service free-tier limits.

## Decision

- Host the public app **only on Azure** for v1.
- Prefer **free/low-cost SKUs** for the first personal/prod-lite deploy (e.g. App Service F1 or Container Apps consumption; cheap DB SKU; low App Insights retention).
- Operator billing: use the **existing Azure subscription / Foundry credits**; isolate the app in its own **resource group + Foundry project** with budget alerts. Separate subscription only if/when public traffic or team billing needs isolation.
- Accept that Azure OpenAI/Foundry is **not** free forever; control spend with quotas, not by leaving Azure.

## Consequences

- Custom domain SSL, performance, and HA may be limited on F1 — acceptable for first deploy.
- If a hard “$0 forever” requirement appears, revisit this ADR; Azure-only would be the wrong constraint.
- Non-Azure PaaS (Railway, Fly, etc.) is out of scope for v1 hosting.
