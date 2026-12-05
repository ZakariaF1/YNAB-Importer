# Architecture Requirements Document — YNAB Statement Importer

**Status:** Target architecture (pre–`GO TO CODE`; no production deploy yet)  
**Date:** 2026-12-05 (Europe/Bucharest)  
**Related:** [ADR index](adr/README.md) · [Diagrams](diagrams/) · [Engineering charter](engineering-charter.md)

This ARD describes the **intended** public product architecture locked in Project planning. Sections that would describe live production are marked accordingly until the app ships.

## Context

### Scope

Public web app: **upload a bank statement → match/suggest payees against the user’s YNAB payees → human confirms → import into a personal YNAB budget/account.**

- Expandable **statement adapters** (thin prod MVP: first format likely ING personal export; dialect TBD).
- **AI-103 evidence path:** Azure AI Foundry + Semantic Kernel for **suggest-only** payee resolution, grounded on the user’s YNAB payee list, with human confirmation and telemetry.
- **Logical multi-tenant** SaaS (shared app/DB; per-user isolation).
- **Azure-only** .NET hosting.

### Out of Scope (v1)

- Bank login, Playwright, credential storage, or scheduled bank sync ([ADR 0001](adr/0001-statement-upload-not-bank-automation.md))
- Company/firm budgeting workflows
- “AI budget concierge,” advice, or wallet reminders
- Inventing categories in-app ([ADR 0006](adr/0006-categories-via-ynab-payee-defaults.md))
- Billing provider in v1 (Stripe/Paddle targeted for v1.1; [ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md))
- Schema/DB-per-customer or Azure-tenant-per-customer isolation ([ADR 0004](adr/0004-logical-multi-tenancy.md))

## Proposed Approach

**Statement-in, YNAB-out.** Treat AI as a bounded enrichment assistant, not the pipeline.

1. User signs in and connects YNAB via OAuth; selects personal budget + account.
2. User uploads a supported statement file to object storage (short TTL, encrypted at rest).
3. Deterministic parse → canonical transaction drafts; exact/fuzzy match to saved YNAB payees.
4. Unknowns → Semantic Kernel payee agent (Foundry-hosted model) with plugins grounded on the payee list; **no auto-commit to YNAB** without UI confirm ([ADR 0005](adr/0005-ai-payee-suggest-human-confirm-caps.md)).
5. Idempotent import; YNAB applies default categories for known payees.
6. Per-user learned keyword→payee rules only after explicit accept; hard monthly AI suggestion caps.

Stack and hosting: **.NET + Semantic Kernel + Azure AI Foundry**, Azure-only ([ADR 0002](adr/0002-dotnet-semantic-kernel-azure-ai-foundry.md), [ADR 0003](adr/0003-azure-only-hosting.md)).

### Diagrams

![C4 Context — YNAB Statement Importer](diagrams/c4-context.svg)

*System context: user uploads statements; Entra External ID, YNAB OAuth, Azure AI Foundry (gpt-4o-mini); no bank login.*

![C4 Containers — YNAB Statement Importer](diagrams/c4-containers.svg)

*Containers: Angular SPA, .NET + Semantic Kernel API, Postgres, blob storage, Key Vault.*

Sources: [C4 Context SVG](diagrams/c4-context.svg) · [C4 Containers SVG](diagrams/c4-containers.svg) · [Mermaid sources](diagrams/README.md).

## Individual Components Roles and Responsibilities

| Component | Role |
| --- | --- |
| **Web UI** | Upload, preview/review table, accept/edit/skip suggestions, dry-run vs commit, job history. Thin presentation. |
| **API / application host** | Auth sessions, YNAB OAuth client, import jobs, quotas, orchestration. Composition root for ports/adapters. |
| **Ingestion / parse workers** | Validate uploads; safe parse of XLS/CSV into `TransactionDraft`; no AI. |
| **Enrichment (rules + SK)** | Rule/fuzzy match first; SK agent for leftovers via plugins (`SearchPayees`, `ProposeKeyword`, apply-after-confirm). |
| **Import service** | Idempotent YNAB writes, flags, dry-run vs commit, job status. |
| **Learning store** | Per-user payee rules after confirm (`starter` / `learned` / `manual`). |
| **Postgres (shared)** | Users, connections, jobs, drafts, rules, AI run meters — keyed by `user_id` / `tenant_id`. |
| **Object storage** | Statement blobs; short retention. |
| **Key Vault** | Secrets and encrypted YNAB token material. |
| **Azure AI Foundry** | Model hosting/governance for payee suggest. |
| **YNAB API** | User-authorized budget/account/payee/transaction operations. |
| **App Insights / logging** | Job traces, redacted AI call logs, cost meters. |

Bounded contexts (logical): Identity & connections · Ingestion · Enrichment · Import · Learning · Observability.

## Deployment

**Target (not yet production):** Azure-only, prefer free/low-cost SKUs for the first hosted instance.

| Concern | Direction |
| --- | --- |
| Compute | App Service Free F1 or Container Apps consumption |
| Data | Shared Postgres (or interim cheap SKU); pick one — avoid over-buy |
| Files | Azure Blob (or equivalent object storage) |
| Secrets | Key Vault |
| AI | Azure AI Foundry / Azure OpenAI (paid beyond trial credits) — quota-capped |
| Isolation | Dedicated resource group + Foundry project on the **existing** operator subscription; budget alerts |
| Billing product | Allowlist/waitlist in v1; Stripe Checkout + portal in v1.1 |

Custom domain SSL, HA, and multi-region are **out of scope** for the first cheap deploy. See [ADR 0003](adr/0003-azure-only-hosting.md).

## Dependencies

| Dependency | Use |
| --- | --- |
| **YNAB API** | OAuth, payees, transactions, budgets/accounts |
| **Azure AI Foundry** | Chat/completion model for payee suggest |
| **Semantic Kernel** | Plugins, agent orchestration, grounding hooks |
| **Identity provider** | Sign-in — exact provider TBD (Microsoft / GitHub / magic link) |
| **Postgres** | Multi-tenant application data |
| **Azure Blob / storage** | Statement files |
| **Key Vault** | Secrets / token encryption keys |
| **App Insights** | Telemetry |
| **Stripe** (v1.1) | Subscriptions, trial→paid, optional top-ups |

## Data Flows/APIs

High-level happy path:

1. **Auth** — user signs in → session.
2. **Connect YNAB** — OAuth → store encrypted tokens → select budget + account.
3. **Upload** — `POST` statement → virus/size checks → blob + `import_job`.
4. **Parse** — worker produces `transaction_drafts`.
5. **Match** — exact/fuzzy against YNAB payees + saved rules (no AI quota).
6. **Suggest** — for unknowns, SK/Foundry call (counts toward monthly cap) → UI review.
7. **Confirm** — accept/edit/skip → optional learn mapping.
8. **Import** — dry-run summary → commit to YNAB (idempotent) → job complete; delete/TTL blob.

Sequence detail for non-trivial flows will be added when APIs are implemented (charter: one sequence diagram per non-trivial API/async flow). Until then, see [container diagram](diagrams/c4-containers.svg).

## Security Concerns

*Describes intended v1 controls for the planned surface. Nothing is live production yet.*

### CIA

| Pillar | Meaning for this system |
| --- | --- |
| **Confidentiality** | Statement contents, YNAB tokens, and AI prompts stay tenant-isolated; AI sees memo/amount/date + payee names — not full account numbers when stripable. |
| **Integrity** | Deterministic parse; AI cannot write to YNAB without human confirm; idempotent imports; audit of AI runs. |
| **Availability** | Single-region cheap SKUs OK for v1; hard AI quotas protect shared Foundry budget from noisy neighbors. |

### AuthN / AuthZ

- App AuthN: one sign-in provider (choice TBD).
- YNAB: per-user OAuth; revoke on disconnect.
- AuthZ: every row scoped by `user_id` / `tenant_id`; no cross-tenant access in data layer (optional Postgres RLS later).

### Secrets

- No bank credentials ever stored ([ADR 0001](adr/0001-statement-upload-not-bank-automation.md)).
- YNAB tokens encrypted (Key Vault / encrypted column); no secrets in git.
- Foundry/API keys in Key Vault / managed identity where possible.

### Transport

- TLS on public endpoints in production; no intentional cleartext API.

### Top risks for this surface

- Malicious XLS (DoS / unsafe parse) — size/row caps; safe parsers; isolate parse worker.
- Prompt injection via memo — treat memos as untrusted; plugin allowlists; model cannot choose arbitrary HTTP.
- Token theft — encrypt, short sessions, disconnect audit.
- Cost abuse — hard per-user monthly AI caps + max unknowns per import.
- GDPR — export/delete account; published statement retention.

### Threat view (headline flows)

| Flow | Assets | What can go wrong | Mitigation |
| --- | --- | --- | --- |
| Upload/parse | Statement file, PII in memos | Malware/DoS, over-retention | Caps, safe parse, short TTL, encrypt at rest |
| AI suggest | Memos, payee list, Foundry spend | Injection, data egress, cost runaway | Grounding + allowlisted plugins; Content Safety; hard quotas |
| YNAB import | OAuth token, budget data | Token theft, duplicate posts | Encrypt tokens; idempotent import; human confirm for AI rows |

### Fitness checks

- CI: build + test + static analysis once code exists (charter).
- Meter every AI call with `user_id`, tokens, estimated cost.
- Quotas enforced server-side (soft warn ~80%, hard block 100%).

## COGS

Order-of-magnitude for tens of users (see [ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md)):

| Cost driver | Notes |
| --- | --- |
| Azure compute/storage/DB | Prefer F1 / consumption / free-trial SKUs for first deploy |
| Azure OpenAI / Foundry | **Not** $0 beyond credits — primary variable cost; hard suggestion caps |
| Key Vault + App Insights | Small; keep retention low |
| Stripe fees (v1.1) | Standard SaaS processing |

**Commercial direction (Accepted):** short trial → paid personal plan with **included** AI suggestion quota; rule/fuzzy match included. **Exact** price and cap numbers remain **Proposed** until pricing freeze (recommendation currently ~€4.90/mo with included monthly suggestions; Stripe in v1.1).
