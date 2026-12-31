# Architecture Requirements Document — YNAB Statement Importer

**Status:** Target architecture (docs current; no production deploy yet)  
**Date:** 2026-12-31 (Europe/Bucharest)  
**Related:** [ADR index](adr/README.md) · [Diagrams](diagrams/) · [Engineering charter](engineering-charter.md)

This ARD describes the **intended** public product architecture. Sections that would describe live production are marked accordingly until the app ships. Application code still waits for explicit `GO TO CODE`; architecture docs are kept current as decisions lock.

## Context

### Scope

Public web app: **upload a bank statement → match/suggest payees against the user’s YNAB payees → human confirms → import into a personal YNAB budget/account.**

The free product is the Romanian-bank bridge YNAB does not provide. Users may start with zero learned memo→payee rules, map leftovers, and teach the matcher.

- Expandable **statement adapters** (thin prod MVP: first format ING personal `.xlsx`). Auto-detect that file. An unsupported file gets a clear error ([ADR 0011](adr/0011-ing-personal-xlsx-adapter.md)).
- **AI-103 evidence path:** Azure AI Foundry **gpt-6-luna** + Microsoft Agent Framework. Both AI actions call `gpt-6-luna`. No-web suggest has **no web tool**, a starting Luna balance of **200 unique unmatched merchants**, and a standing refill of **50**. One no-web Luna request uses a saved batch size, default **10**, range **10–50**. The user can spend that balance by selecting merchants, or by an automatic toggle that is **off by default** and warns when enabled. The user may instead select merchants and spend a **one-time 10** web-search credits, which call the same model with `web_search`. Human confirmation and telemetry on both ([ADR 0005](adr/0005-ai-payee-suggest-human-confirm-caps.md), [ADR 0008](adr/0008-foundry-luna-free-paid-web-search.md)).
- **Logical multi-tenant** SaaS (shared app/DB; per-user isolation).
- **Azure-only** .NET hosting.

### Out of Scope (v1)

- Bank login, Playwright, credential storage, or scheduled bank sync ([ADR 0001](adr/0001-statement-upload-not-bank-automation.md))
- Company/firm budgeting workflows
- “AI budget concierge,” advice, or wallet reminders
- Inventing categories in-app. The user owns correct payee rename and categorization settings in YNAB ([ADR 0006](adr/0006-categories-via-ynab-payee-defaults.md))
- Billing provider in v1 (Stripe/Paddle targeted for v1.1; [ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md))
- Schema/DB-per-customer or Azure-tenant-per-customer isolation ([ADR 0004](adr/0004-logical-multi-tenancy.md))
- Foundry file-search RAG, lista-firme / listafirme scrape, scheduled or email-delivered merchant research ([ADR 0008](adr/0008-foundry-luna-free-paid-web-search.md))
- Creating new YNAB payees via AI
- Azure Language PII detection, Language MCP, named entity recognition, speech, Voice Live, and Azure Translator ([ADR 0009](adr/0009-v1-deterministic-redaction-not-language-pii.md))
- CSV, PDF, legacy `.xls`, and ING business until a real sample of that dialect is inspected ([ADR 0011](adr/0011-ing-personal-xlsx-adapter.md))
- An evaluation platform. v1 keeps a Postgres miss list and a practice file ([ADR 0012](adr/0012-evaluation-miss-list-no-platform.md))

## Proposed Approach

**Statement-in, YNAB-out.** Treat AI as a bounded enrichment assistant, not the pipeline. Free is not “upload → parse → commit” with no review: unmatched rows still need a payee before they land in YNAB.

1. User signs in with Entra External ID and connects YNAB via OAuth; selects personal budget + account ([ADR 0013](adr/0013-entra-external-id-and-ynab-oauth.md)).
2. User uploads a supported statement file to object storage (short TTL, encrypted at rest). v1 accepts the ING personal `.xlsx` only.
3. Deterministic parse → canonical transaction drafts; exact/fuzzy match to saved YNAB payees and learned rules. Find the table by the header labels. Skip preamble identity rows. Ignore `Balanta` for the amount. Keep the original memo. Card purchase and correction take the merchant string from the merchant-location field. Online payment fields are clues, not a finished shop. Transfers, credits, fund transfers, and cash do not invent a shop ([ADR 0011](adr/0011-ing-personal-xlsx-adapter.md)).
4. Unknowns → user selects unmatched merchants and chooses no-web Luna or web search, or turns on the default-off automatic Luna toggle after the warning. The review row keeps the original memo so the user can map a transfer between their own accounts, or a transaction from a family member. Content Safety runs on that memo. If it is allowed, the API strips identifiers from the outbound Luna payload. No-web Luna is a capped Foundry **gpt-6-luna** suggest via Microsoft Agent Framework, grounded on the payee list, **no web tool**. One Luna request respects the saved batch size. User may also map leftovers by hand. Each suggested row offers Approve, Edit, or One-off. Confidence `high` prefills the payee dropdown; `medium`, `low`, or no usable suggestion leaves it empty and required. **No auto-commit to YNAB** without UI confirm ([ADR 0005](adr/0005-ai-payee-suggest-human-confirm-caps.md), [ADR 0009](adr/0009-v1-deterministic-redaction-not-language-pii.md)).
5. **Web search (v1):** the user selects unmatched merchants and may choose an in-app Foundry web-search report instead of no-web Luna, then reviews payees on preview rows. The outbound query is the merchant text after the identifier strip, not the full memo. Web search is never auto-run. Until Stripe in v1.1, each allowlisted user has a one-time 10 web-search credits ([ADR 0008](adr/0008-foundry-luna-free-paid-web-search.md), [ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md), [ADR 0009](adr/0009-v1-deterministic-redaction-not-language-pii.md)).
6. Idempotent import. Dedupe key: `date|amount|account_id|normalized_memo`. YNAB applies the user’s payee categorization settings for known payees. The importer makes no category assumption. The user is responsible for correct payee rename and category management in the YNAB account.
7. Per-user learned merchant-string→payee rules after Approve, including after Edit; Luna starting balance **200**; standing refill **50**; batch **10–50**; one-time **10** web-search credits. One-off does not save the rule.

Stack and hosting: **Angular + .NET + Microsoft Agent Framework in the ASP.NET API + Azure AI Foundry gpt-6-luna**, Azure-only. Foundry hosts the model. The API owns agent instructions and tools. The first deploy is Container Apps consumption, scaled to zero ([ADR 0002](adr/0002-dotnet-semantic-kernel-azure-ai-foundry.md), [ADR 0003](adr/0003-azure-only-hosting.md), [ADR 0008](adr/0008-foundry-luna-free-paid-web-search.md), [ADR 0010](adr/0010-poc-container-apps-and-cogs.md), [ADR 0013](adr/0013-entra-external-id-and-ynab-oauth.md)).

### Diagrams

![C4 Context — YNAB Statement Importer](diagrams/c4-context.svg)

*System context: user uploads statements; Entra External ID, YNAB OAuth, Azure AI Foundry (gpt-6-luna; user-chosen web search); no bank login.*

![C4 Containers — YNAB Statement Importer](diagrams/c4-containers.svg)

*Containers: Angular SPA, .NET + Microsoft Agent Framework API, Postgres, blob storage, Key Vault.*

![Sequence — import preview and confirm](diagrams/sequence-import-review.svg)

*No-web Luna path: upload → parse → match → preview → select merchants or one default-off automatic Luna batch → Content Safety and identifier strip → Approve / Edit / One-off → YNAB commit. Selected merchants can also spend web-search credits.*

![Sequence — merchant web search](diagrams/sequence-merchant-web-search.svg)

*Web-search path: select unmatched merchants → Content Safety and merchant-query strip → spend web-search credits → Foundry gpt-6-luna + web search → in-app report → Approve / Edit / One-off. Confirm still required.*

Sources: [diagrams README](diagrams/README.md).

## Individual Components Roles and Responsibilities

| Component | Role |
| --- | --- |
| **Web UI** | Angular. Upload, preview/review table with the original bank memo, merchant multi-select, Luna searches, Web searches, saved Luna batch size, default-off automatic Luna toggle with an enable warning, editable merchant string and payee, high-confidence prefill, Approve / Edit / One-off, merchant web-search report, dry-run vs commit, job history. Thin presentation. |
| **API / application host** | Auth sessions, YNAB OAuth client, import jobs, Luna and web-search quotas, orchestration. Runs the Agent Framework payee agent: instructions and tools live in this code. Composition root for ports/adapters. |
| **Ingestion / parse workers** | Auto-detect the ING personal `.xlsx`. Reject any other file with a clear error. Find the header by labels, skip preamble identity rows, and parse date, debit or credit, and the original memo into `TransactionDraft`. No AI. |
| **Enrichment (rules + Agent Framework)** | Rule/fuzzy match first; no-web Luna suggest for selected or automatically suggested leftovers, within the Luna balance and batch size; user-chosen web-search report against the separate credit meter; tools (`SearchPayees`, `ProposeKeyword`, apply-after-confirm). Before Foundry, the API strips identifiers from outbound Luna payloads and sends web search a merchant query, not the full memo. |
| **Import service** | Idempotent YNAB writes, flags, dry-run vs commit, job status. |
| **Learning store** | Per-user payee rules after Approve or Edit (`learned` / `manual`). One-off does not save the rule. First import may start at zero rules. |
| **Evaluation miss list** | Tenant-scoped Postgres rows for the operator to read: merchant string, suggested payee, chosen payee, and Approve / Edit / One-off. No full memo. Kept 90 days. Not an evaluation platform ([ADR 0012](adr/0012-evaluation-miss-list-no-platform.md)). |
| **Postgres (shared)** | Users, connections, jobs, drafts, rules, miss-list rows, and the Luna / web-search meter tables that enforce quotas — keyed by `user_id` / `tenant_id`. |
| **Object storage** | Statement blobs; deleted on success, otherwise within 7 days. |
| **Key Vault** | Secrets and encrypted YNAB token material. |
| **Azure AI Foundry** | Hosts the `gpt-6-luna` deployment. Web-search calls enable Foundry `web_search` (Web IQ) on that same model. Does not host the production agent loop. |
| **YNAB API** | User-authorized budget/account/payee/transaction operations. |
| **Azure Application Insights / logging** | Stores job traces, redacted AI call logs, and security events. Foundry Observability reads this same resource. Quota and cost truth stay in Postgres. |

Bounded contexts (logical): Identity & connections · Ingestion · Enrichment · Import · Learning · Observability.

## Deployment

**Target (not yet production):** Azure-only. First deploy accepted for now in [ADR 0010](adr/0010-poc-container-apps-and-cogs.md).

| Concern | Direction |
| --- | --- |
| Compute | Container Apps consumption, min replicas 0, max replicas 1, 0.5 vCPU / 1 GiB, default 5-minute idle close. Image on GitHub Container Registry |
| Health | Container Apps startup and liveness on `/health/live`; readiness on `/health/ready` (Postgres, blob, Key Vault unwrap). No outside keep-alive ping. Foundry, YNAB, and Content Safety stay degraded only |
| Data | Shared PostgreSQL Flexible Server B1ms, 32 GiB, HA off, left running. Row drafts deleted about 7 days after a successful import. Job summaries stay |
| Files | Azure Blob; statement files deleted on success, otherwise within 7 days |
| Secrets | Key Vault |
| AI | Deploy Foundry `gpt-6-luna` (paid beyond trial credits). Agent instructions and tools run in the ASP.NET API. Separate meters: carried no-web Luna balance, and web-search credits. |
| Isolation | Dedicated resource group + Foundry project on the **existing** operator subscription. Tag each resource with the app name. The Azure bill shows the app cost and cannot name the importer user. Resource-group budget alert $25 for the proof of concept, plus the Foundry budget alert |
| Billing product | Allowlist/waitlist in v1; Stripe Checkout + portal in v1.1 |

Custom domain SSL, HA, and multi-region are **out of scope** for the first cheap deploy. See [ADR 0003](adr/0003-azure-only-hosting.md) and [ADR 0010](adr/0010-poc-container-apps-and-cogs.md).

## Dependencies

| Dependency | Use |
| --- | --- |
| **YNAB API** | OAuth, payees, transactions, budgets/accounts |
| **Azure AI Foundry** | `gpt-6-luna` for payee suggest; `web_search` for user-chosen merchant reports |
| **Microsoft Agent Framework** | .NET library inside the ASP.NET API: instructions, custom tools, grounding hooks |
| **Entra External ID** | Sign-in / AuthN |
| **Postgres** | Multi-tenant application data |
| **Azure Blob / storage** | Statement files |
| **Key Vault** | Secrets / token encryption keys |
| **Azure Application Insights** | Trace store. Foundry Observability and Azure Monitor read it |
| **Stripe** (v1.1) | Subscriptions, free→paid entitlements, optional web-search top-ups |

## Data Flows/APIs

High-level happy path:

1. **Auth** — user signs in → session.
2. **Connect YNAB** — OAuth → store encrypted tokens → select budget + account.
3. **Upload** — `POST` statement → virus/size checks → auto-detect the ING personal `.xlsx` or reject the file → blob + `import_job`.
4. **Parse** — worker produces `transaction_drafts` with the original memo. No AI parse.
5. **Match** — exact/fuzzy against YNAB payees + saved rules (no AI quota).
6. **Suggest** — preview unmatched merchants. User selects merchants and chooses Luna searches or Web searches, or enables the default-off automatic Luna toggle after the warning. The review row still shows the original memo. Content Safety runs on that memo. If it is allowed, the API strips IBANs, account-number-like identifiers, emails, phones, and Romania personal numeric codes from the outbound Luna payload. Both actions call `gpt-6-luna`. One no-web Luna request respects the saved batch size and counts **1** per unique merchant against the starting balance of 200 and later standing refill of 50 → UI review. Confidence `high` prefills the payee; lower confidence leaves it empty. User may map by hand.
7. **Web search** — user-selected unmatched merchants → Content Safety on the original memo → merchant query with identifiers stripped and merchant text kept → Foundry `gpt-6-luna` + `web_search` → in-app report → review on rows. The full memo is not the search query. Counts against the one-time web-search credits. Never auto-run.
8. **Confirm** — Approve saves the merchant string and payee; Edit then approve saves the edited payee; One-off uses the payee on this import only. A row with no payee is not written to YNAB.
9. **Import** — dry-run summary → commit to YNAB, skipping duplicates of `date|amount|account_id|normalized_memo` → job complete; delete/TTL blob. Delete row drafts about 7 days after success and keep the job summary.

Sequence diagrams: [import preview and confirm](diagrams/sequence-import-review.svg) · [merchant web search](diagrams/sequence-merchant-web-search.svg).

## Security Concerns

*Describes intended v1 controls for the planned surface. Nothing is live production yet.*

### CIA

| Pillar | Meaning for this system |
| --- | --- |
| **Confidentiality** | Statement contents, YNAB tokens, and AI prompts stay tenant-isolated. The review row keeps the original memo so the user can map a transfer between their own accounts, or a transaction from a family member. Before Luna or web search, the API deterministically strips IBANs, account-number-like identifiers, emails, phones, and Romania personal numeric codes. Web search sends merchant text, not the full memo. Person names may remain on a Luna payload when a transfer memo needs them. Azure Language PII stays out of v1 ([ADR 0009](adr/0009-v1-deterministic-redaction-not-language-pii.md)). |
| **Integrity** | Deterministic parse; AI cannot write to YNAB without human confirm; idempotent imports; audit of AI runs. |
| **Availability** | Single-region cheap SKUs OK for v1; hard Luna and web-search quotas protect shared Foundry budget from noisy neighbors. |

### AuthN / AuthZ

- App AuthN: Entra External ID.
- YNAB: per-user OAuth; revoke on disconnect.
- AuthZ: every row scoped by `user_id` / `tenant_id`; no cross-tenant access in data layer (optional Postgres RLS later).

### Secrets

- No bank credentials ever stored ([ADR 0001](adr/0001-statement-upload-not-bank-automation.md)).
- YNAB tokens encrypted (Key Vault / encrypted column); no secrets in git.
- Foundry/API keys in Key Vault / managed identity where possible.

### Transport

- TLS on public endpoints in production; no intentional cleartext API.

### Top risks for this surface

- Malicious spreadsheet (DoS / unsafe parse) — size/row caps; safe parsers; isolate parse worker.
- Prompt injection via memo — treat memos as untrusted; plugin allowlists; model cannot choose arbitrary HTTP.
- Token theft — encrypt, short sessions, disconnect audit.
- Cost abuse — Luna starting balance of 200, standing refill of 50, batch size 10–50, and one-time 10 web-search credits. Automatic Luna suggest is off by default, warns when enabled, and stops after one batch. Web search is never auto-run.
- Web-search egress — deterministically redacted merchant query; results untrusted; no registry scrape. Azure Language PII is a later option, not a v1 dependency ([ADR 0009](adr/0009-v1-deterministic-redaction-not-language-pii.md)).
- GDPR — export/delete account, including meters and logs; published statement and telemetry retention.
- Log leakage — statement rows, memos, tokens, raw prompts, and full search payloads stay out of App Insights.

### Threat view (headline flows)

| Flow | Assets | What can go wrong | Mitigation |
| --- | --- | --- | --- |
| Upload/parse | Statement file, PII in memos | Malware/DoS, over-retention | Caps, safe parse, short TTL, encrypt at rest |
| Luna suggest | Memos, payee list, Foundry spend | Injection, data egress, cost runaway | Content Safety on the original memo; deterministic identifier strip before Foundry; grounding + allowlisted plugins; starting balance 200, standing refill 50, batch 10–50; no web tool on Luna; automatic Luna off by default and warns when enabled |
| Web search | Merchant query, Foundry + search spend | Memo leakage, untrusted web results, cost runaway | User-initiated only; merchant query after identifier strip; full memo not sent; treat results as untrusted; Postgres credit meter plus `tool_usage.web_search.num_requests`; one-time 10 until Stripe |
| Logging | Memos, tokens, prompts, tenant data | PII or secrets copied into App Insights | Structured redacted logs; production debug off; Postgres remains the quota record |
| YNAB import | OAuth token, budget data | Token theft, duplicate posts | Encrypt tokens; idempotent import; human confirm for AI rows |

### Logging and meters

Postgres is the source of truth for Luna caps, web-search credits, refunds, and FinOps. Azure Application Insights stores traces. Foundry Observability is a viewer of that Application Insights resource. The Foundry playground is for spike and test chats. A production user call appears in Foundry Traces only after the ASP.NET API exports Agent Framework telemetry to the Application Insights resource connected to the Foundry project. A missing telemetry event must not change a quota. Agent host alternatives are in [ADR 0002](adr/0002-dotnet-semantic-kernel-azure-ai-foundry.md).

Each AI run record keeps `user_id`, `import_job_id`, `ai_run_id`, Foundry response id, model, tokens, latency, outcome, estimated cost, and whether the web tool was enabled. A web-search run also stores `tool_usage.web_search.num_requests`. The customer credit stays one unique merchant. The request count is the Azure bill.

Correlate one import with `user_id`, `import_job_id`, and `ai_run_id` on the same trace.

Record these events: quota warn when the Luna balance is low, hard block, credit consume, refund, Content Safety skip, Approve / Edit / One-off, parse failure, dedupe skip, YNAB commit success or partial failure, sign-in failure, YNAB connect or disconnect, and upload reject. After row drafts expire, the job summary keeps decision counts so accept rate and import failure rate can still be measured.

Never write statement contents, full memos, YNAB tokens, OAuth codes, raw prompts, payee lists, or full web-search payloads to logs. Log a merchant key or hash, redacted-query length, citation count, and outcome.

Production logging stays structured info. The charter debug flag stays off unless an operator turns it on for a short window. Agent Framework content recording stays off in production, so prompts, tool arguments, and model output stay out of traces.

Keep Application Insights traces, Postgres `ai_runs`, and durable quota and security events for **90 days**. Keep miss-list rows for **90 days** ([ADR 0012](adr/0012-evaluation-miss-list-no-platform.md)). Live Luna and web-search balances stay while the account exists. Monthly counters stay for the account life. Account delete removes or anonymizes meters, miss-list rows, and logs.

A full logging ADR still waits for the threat-model detail pass. The retention days above are decided.

Alert on Azure budget, Foundry errors, import failure rate, and a sudden jump in web-search requests.


### Fitness checks

- CI: build + test + static analysis once code exists (charter).
- Meter every AI call in Postgres with `user_id`, tokens, web-tool flag, `num_requests` when web search ran, and estimated cost.
- Quotas enforced server-side from those Postgres meters (soft warn ~80%, hard block 100%).
- Application Insights traces carry the correlation ids above and none of the forbidden log fields. The spike confirms those traces are visible in Foundry Observability.
- Outbound Luna payloads and web-search queries contain none of the v1 identifier patterns after the deterministic strip. The review row still shows the original memo.
- Before a change ships, the synthetic ING personal practice file and answer key run. The miss list stays in Postgres and out of Application Insights ([ADR 0012](adr/0012-evaluation-miss-list-no-platform.md)).

## COGS

First-deploy planning estimate, accepted for now 2026-12-31. List prices checked that day; confirm in the Azure calculator. The calculator scenario is Proposed in [ADR 0014](adr/0014-poc-pricing-calculator-scenario.md). See also [ADR 0010](adr/0010-poc-container-apps-and-cogs.md) and [ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md).

| Cost driver | Notes |
| --- | --- |
| Container Apps compute | About **$0** at proof-of-concept traffic if minimum replicas stays 0 and the free grant applies |
| Image registry | GHCR **$0**. ACR Basic would be about **$5/month** |
| PostgreSQL Flexible Server B1ms, 32 GiB | **$0** if the 12-month free grant remains; otherwise about **$18–19/month** with storage. This is the always-on floor |
| Blob, Key Vault, App Insights, Entra External ID | Small or free at this volume |
| Azure AI Foundry `gpt-6-luna` | **Not** $0 beyond credits. Hard suggestion caps. Ten new users spending the starting caps: about **$2–6**. Fifty: about **$8–20** |
| Foundry `web_search` (Web IQ) | About **$0.007** per search. Until Stripe, one-time 10 searches per user. Direct Web IQ APIs are not a second v1 path. |
| Stripe fees (v1.1) | Standard SaaS processing |

**Proof-of-concept monthly floor:** about **$0–2** if Azure free grants still apply; about **$18–22** in West Europe if they do not. The same proof of concept on App Service B1 plus paid Postgres is about **$31–35**. Dollar figures stay a planning estimate until the calculator and the Foundry spike replace them. The calculator inputs are in [ADR 0014](adr/0014-poc-pricing-calculator-scenario.md), still Proposed.

**Commercial direction (Accepted):** free import bridge + matcher + capped no-web `gpt-6-luna`. The user selects merchants to spend either the Luna balance or web-search credits. Web search also calls `gpt-6-luna`, with `web_search` enabled. Rule/fuzzy match included. Frozen v1 figures: Luna starting balance **200**, standing refill **50**, batch **10–50**, one-time web-search credits **10**. Paid € and later credit price remain **Proposed** until the v1.1 freeze ([ADR 0007](adr/0007-pricing-trial-and-stripe-phasing.md), [ADR 0008](adr/0008-foundry-luna-free-paid-web-search.md)). Stripe in v1.1.
