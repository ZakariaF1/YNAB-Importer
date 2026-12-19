# ADR 0004 — Logical multi-tenancy (shared DB)

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Expected early scale is tens of users (≈10–50), not enterprise B2B isolation. Isolation still has to be real: statement rows, YNAB tokens, and payee rules are tenant-owned.

## Decision

- **Logical multi-tenant:** one shared application and **one shared database**.
- Isolate data with `user_id` / `tenant_id` on every tenant-owned row (optional Postgres RLS later).
- For v1, **one signed-in person = one tenant = one billing account = one YNAB connection set**.
- Do **not** provision one Azure tenant or database per customer.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Schema or database per customer** | Stronger physical isolation and simpler “delete this tenant’s DB” stories. | Rejected at this scale. Ops cost is overkill for ~10–50 users and low ARPU. |
| **B. Azure subscription or Entra tenant per customer** | Enterprise-style tenant isolation. | Rejected. That is the wrong layer for a consumer importer. It does not match the buyer or the cost model. |
| **C. Shared app + shared DB + `user_id` / `tenant_id`** | Cheap, standard micro-SaaS, enough isolation with one data-access layer. | **Chosen.** Tenant scope is enforced in repositories from day one. Optional Postgres RLS later. Team/org tenancy waits for a real buyer. |

## Consequences

- Schema and repositories must enforce tenant scope in the data-access layer from day one.
- Team/org tenancy is deferred until a real buyer asks.
- Cost and ops stay aligned with low ARPU ([ADR 0007](0007-pricing-trial-and-stripe-phasing.md)).
