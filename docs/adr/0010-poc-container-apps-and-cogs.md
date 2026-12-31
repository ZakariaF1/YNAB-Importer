# ADR 0010 — First deploy on Container Apps; proof-of-concept COGS

**Status:** Accepted for now  
**Date:** 2026-12-31 (Europe/Bucharest)

## Context

[ADR 0003](0003-azure-only-hosting.md) locked Azure-only hosting and left the first compute SKU open between App Service Free F1 and Container Apps consumption. A certification proof of concept needs a public Azure URL without an always-on App Service plan. App Service B1 is about $12–13/month before Postgres, which is too much if nobody is paying yet. Vercel Hobby is free, and it is not Azure, and its free tier is for non-commercial personal use.

The monthly floor is the database, not the app. Postgres holds quotas, jobs, and sign-in state, so a public proof of concept leaves Flexible Server running. Container Apps can scale to zero. Cold start is the first request after the idle cooldown, not a daily timer.

## Decision

Accepted for the first deploy. Revisit the warm-host move if real users appear. Azure-only hosting stays locked.

1. Host the app on **Azure Container Apps consumption**, **minimum replicas 0**, **maximum replicas 1**. Start at **0.5 vCPU / 1 GiB**.
2. Keep the default idle close of **300 seconds** after the last request. Do not set minimum replicas to 1 for this proof of concept.
3. Pull the image from **GitHub Container Registry**. Do not start Azure Container Registry Basic for this deploy.
4. Use the Container Apps startup, liveness, and readiness probes only. Startup and liveness call `/health/live`. Readiness calls `/health/ready` and checks Postgres, blob storage, and Key Vault unwrap. Foundry, YNAB, and Content Safety stay degraded dependencies. Do not add an outside ping that keeps the replica awake. Public probe responses stay status text only.
5. Use PostgreSQL Flexible Server **B1ms**, **32 GiB**, HA off, and leave it running. Stopping it does not remove the storage bill, and a stopped server starts itself again after 7 days.
6. Planning COGS, list prices checked 2026-12-31, USD before tax. Confirm in the Azure pricing calculator before create.
   - If the 12-month Azure free grants still apply: about **$0–2/month**, plus Foundry pennies.
   - If those grants are gone: about **$18–22/month** in West Europe, almost all Postgres.
   - The same proof of concept on App Service B1 plus paid Postgres: about **$31–35/month**.
   - Capped first-month AI if every new user spends the starting Luna 200 and the one-time 10 web-search credits: about **$2–6** for 10 users, about **$8–20** for 50 users.
7. Set a resource-group budget alert at **$25** before the first deploy, and keep the Foundry budget alert from ADR 0003.

Exact dollar figures stay a planning estimate. The calculator scenario for that check is Proposed in [ADR 0014](0014-poc-pricing-calculator-scenario.md). The Foundry spike replaces the AI sketch with real token counts and `tool_usage.web_search.num_requests`.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. App Service Free F1** | Named in ADR 0003 as a first cheap SKU. | Rejected for this deploy. F1 unloads after idle, custom domains and always-on are limited, and the free tier is a weaker fit for a containerized ASP.NET plus Angular app than Container Apps scale-to-zero. |
| **B. App Service B1, always warm** | No cold start. About $12–13/month for the plan alone. | Rejected for the certification proof of concept. Nobody is paying yet, and B1 does not remove the Postgres bill. A later move to B1 stays open if real users arrive. |
| **C. Container Apps with minimum replicas 1** | Avoids cold starts while staying on Container Apps. | Rejected for now. One warm replica bills idle time all month and lands near the B1 price band. |
| **D. Vercel free / Hobby** | $0 app host. | Rejected. Hosting stays Azure-only ([ADR 0003](0003-azure-only-hosting.md)). Hobby is for non-commercial personal use. |
| **E. Azure Container Registry Basic** | First-party image registry. | Rejected for the first deploy. Basic is about $5/month even when idle. GHCR holds the image at $0 for this traffic. |
| **F. External uptime ping** | Keeps the app warm and shows uptime. | Rejected. A ping keeps the replica allocated and spends the Container Apps free grant. Platform probes are enough. |
| **G. Container Apps consumption, scale to zero, GHCR, Postgres B1ms left running** | Stays on Azure, pays app compute only while someone uses it, and keeps the always-on floor to the database. | **Chosen** for the first deploy. |

## Consequences

- The first request after 5 minutes idle is a cold start. Two visits hours apart are two cold starts. Two visits two minutes apart share one warm session.
- Compute for a few dozen opens a month can stay inside the Container Apps free grant. Postgres is the monthly floor when free grants are gone.
- A later move to one warm Container Apps replica, or to App Service B1, does not require a rewrite if the app stays ordinary ASP.NET plus Angular on Azure.
- Log and meter retention days are recorded in the [ARD](../ard.md). A full logging ADR still waits on the threat-model detail pass.
- Design patterns stay open until after the bounded-context diagram.
