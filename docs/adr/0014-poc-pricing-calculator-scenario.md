# ADR 0014 — Proof-of-concept pricing calculator scenario

**Status:** Proposed  
**Date:** 2026-12-31 (Europe/Bucharest)

## Context

[ADR 0010](0010-poc-container-apps-and-cogs.md) accepted the first-deploy host for now: Container Apps consumption, scale to zero, GHCR, and PostgreSQL Flexible Server B1ms with 32 GiB left running. The dollar figures in that ADR are a planning estimate. The next step is an Azure pricing calculator run, then a final cost decision.

This ADR records the calculator scenario to enter. It does not replace the ADR 0010 host decision, and it does not freeze a monthly bill. Calculator totals, whether free grants apply, and Foundry token counts stay open until the estimate comes back.

The deploy uses the existing Azure subscription ([ADR 0003](0003-azure-only-hosting.md)). The 12-month Postgres and blob grants are for new Azure customers only, so this scenario prices pay-as-you-go list cost. Container Apps, Log Analytics, Entra External ID, and the first 100 GB of internet egress have monthly included amounts that are not limited to those 12 months.

Region is not locked. This scenario uses **West Europe** on every line, because the ADR 0010 planning estimate used West Europe. Currency is **USD**. Month length is **730 hours**. No savings plan and no reserved capacity.

## Decision

Enter the scenario below in the Azure pricing calculator. Keep this ADR **Proposed** until that estimate is recorded here and a final cost decision is made.

### Scenario

| Setting | Value |
| --- | --- |
| Purpose | Certification proof of concept, public URL, scale to zero |
| People | 1 |
| Opens | 60 per month. Planning estimate, not a measured count |
| Visit length | 35 minutes, plus the 300 second idle close |
| Replica time | 40 minutes per isolated open, 40 hours per month |
| Support | None |
| Dev/test pricing | Off |

Two opens inside the same 5 minutes share one warm period, so real replica time can be lower than 40 hours.

### Azure Container Apps

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Plan | Consumption |
| Environment | Consumption only. No dedicated workload profile |
| Apps | 1 |
| vCPU | 0.5 |
| Memory | 1 GiB |
| Minimum replicas | 0 |
| Maximum replicas | 1 |
| Active time | 40 hours = 144,000 seconds |
| Active vCPU-seconds | 72,000 |
| Active memory | 144,000 GiB-seconds |
| Idle vCPU-seconds | 0 |
| Idle memory | 0 GiB-seconds |
| HTTP requests | 100,000 per month |
| GPU | None |
| Private endpoint | Off |
| Planned maintenance charge | Off |
| Virtual network | None |

Idle seconds stay 0 because idle billing applies only when minimum replicas is above 0. With minimum replicas at 0, the running replica bills at the active rate, including the 5-minute cooldown.

The 100,000 request figure is a planning ceiling. The real request count is unknown until the app runs. Health-probe requests are not billed and stay out of this number. The free grant is 2 million requests, 180,000 vCPU-seconds, and 360,000 GiB-seconds per subscription per month.

### Azure Database for PostgreSQL

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Deployment | Flexible Server |
| Tier | Burstable |
| Instance | B1ms, 1 vCore, 2 GiB |
| Compute | 730 hours, server left running |
| Storage | 32 GiB |
| Storage type | Premium SSD |
| Extra IOPS | None |
| High availability | Off |
| Backup | Locally redundant |
| Geo-redundant backup | Off |
| Backup retention | 7 days |
| Backup storage used | 32 GiB or less |
| Read replica | None |

Included backup is 100% of provisioned storage. If the calculator asks for backup GB, enter 32 and confirm the backup line is $0 unless used backup is above 32 GiB.

### Storage account

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Type | General Purpose v2 |
| Performance | Standard |
| Access tier | Hot |
| Redundancy | LRS |
| Capacity | 1 GB block blob |
| Write operations | 10,000 |
| Read operations | 40,000 |
| Other operations | 30,000 |
| Cool / archive | 0 |
| File share | None |

1 GB and the operation counts are planning ceilings. Statement files are deleted on success or within 7 days.

### Key Vault

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Tier | Standard |
| Secret operations | 5,000 |
| Key operations, RSA 2048 | 30,000 |
| Advanced keys | 0 |
| HSM keys | 0 |
| Certificate renewals | 0 |
| Managed HSM | None |

The 30,000 key operations assume readiness unwraps about once every 5 seconds across the 40 replica-hours. The probe interval is not locked. A longer readiness period lowers this number.

### Azure Monitor

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Log Analytics plan | Pay-as-you-go |
| Table plan | Analytics Logs |
| Data ingested | 1 GB per month |
| Retention | 90 days |
| Application Insights | Workspace-based, same 1 GB |
| Web tests | 0 |
| Extra alerts | 0 |
| Data export | Off |
| Sentinel | Off |

1 GB is a planning ingestion figure. The first 5 GB per billing account is free. Application Insights keeps 90 days inside the included retention.

### Bandwidth

| Field | Enter |
| --- | --- |
| Source | West Europe |
| Internet egress | 5 GB |
| Inter-region transfer | 0 |

5 GB is a planning egress figure. The first 100 GB of internet egress from Europe is free. Inbound data is free.

### Microsoft Entra External ID

| Field | Enter |
| --- | --- |
| Core monthly active users | 5 |
| SMS | 0 |
| Other add-ons | Off |

The first 50,000 monthly active users are free.

### Content Safety

| Field | Enter |
| --- | --- |
| Region | West Europe |
| Tier | Standard |
| Text records | 5,000 |
| Images | 0 |

The Content Safety SKU is not locked. Standard at 5,000 records prices the paid path at the free-tier cap. A text record is up to 1,000 characters. The free tier stops at 5,000. If this proof of concept stays on the free tier, set the line to Free and 5,000 records.

### Foundry model and web search

| Field | Enter |
| --- | --- |
| Model | gpt-6-luna |
| Context | Short |
| Deployment | Data Zone, if the calculator offers it for West Europe. Otherwise Global |
| Input tokens | 2 million |
| Cached input | 0 |
| Output tokens | 0.5 million |
| Web search calls | 10 |

The token ceilings are placeholders for one person spending the starting Luna balance of 200. They are not measured usage. Web search is 10 because the proof-of-concept allowance is a one-time 10 credits, and one credit can produce more than one billable search call. If the calculator has no web-search meter, price search separately.

### Leave out

Azure Container Registry, App Service, Container Apps dedicated plan, a warm replica, GPU, private endpoint, VNet, Application Gateway, Front Door, Azure Files, geo-redundant Postgres backup, HA, read replica, Azure Language PII, custom domain purchase, and a support plan.

### Second estimate

A second calculator run may use the plan-scale ceiling. Change only these lines. Postgres, storage size, Key Vault tier, and region stay the same.

| Line | Change to |
| --- | --- |
| Opens | 200 |
| Container Apps active time | 133.3 hours = 480,000 seconds |
| Active vCPU-seconds | 240,000 |
| Active GiB-seconds | 480,000 |
| HTTP requests | 300,000 |
| Key Vault key operations | 100,000 |
| Blob reads | 120,000 |
| Entra monthly active users | 50 |
| Content Safety text records | 20,000 |
| Luna input tokens | 20 million |
| Luna output tokens | 5 million |
| Web search calls | 500 |

The token and search figures assume 50 new users each spend the starting Luna 200 and the one-time 10 searches. They are ceilings.

### What the estimate must include

- Region and currency
- Whether the calculator was signed in for agreement pricing
- Whether free grants were applied
- The monthly total
- Each service subtotal
- Any field the calculator required that is missing from this scenario

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Keep only the ADR 0010 planning dollars** | Those figures already exist. | Rejected as the next step. ADR 0010 already says to confirm them in the calculator before create. |
| **B. Price a warm replica or App Service B1 as the main scenario** | No cold start. | Rejected for this estimate. The accepted first deploy scales to zero. A warm host can be priced later if real users arrive. |
| **C. Assume the 12-month free grants apply** | A new free account can make Postgres $0 for 12 months. | Rejected as the calculator baseline. The deploy uses the existing subscription, which may not qualify. |
| **D. Wait for measured opens, requests, and tokens before any calculator run** | Measured usage is more exact. | Rejected as the only step. The app is not deployed yet. The calculator can price the locked SKUs now, with planning ceilings labeled as such. |
| **E. Price the ADR 0010 shape in West Europe, pay-as-you-go, with labeled planning ceilings** | Matches the accepted host and gives the calculator a complete bill of materials. | **Chosen** for this in-progress estimate. The final monthly figure waits on the calculator result. |

## Consequences

- ADR 0010 stays the accepted-for-now host decision. This ADR holds the calculator inputs only.
- Planning ceilings for requests, blob operations, Key Vault operations, log ingestion, egress, Content Safety records, and Luna tokens can be replaced after the estimate, and again after the Foundry spike.
- The final cost decision stays open until the calculator totals are written into this ADR.
- Application coding still waits for `GO TO CODE`.
