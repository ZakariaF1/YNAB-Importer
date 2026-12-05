# ADR 0004 — Logical multi-tenancy (shared DB)

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Expected early scale is tens of users (≈10–50), not enterprise B2B isolation. Alternatives:

| Model | Fit |
| --- | --- |
| Shared DB + `user_id` / `tenant_id` | Cheap, standard micro-SaaS |
| Schema/DB per customer | Ops overkill at this scale |
| Azure subscription / Entra tenant per customer | Wrong layer for consumer importer |

## Decision

- **Logical multi-tenant:** one shared application and **one shared database**.
- Isolate data with `user_id` / `tenant_id` on every tenant-owned row (optional Postgres RLS later).
- For v1, **one signed-in person = one tenant = one billing account = one YNAB connection set**.
- Do **not** provision one Azure tenant or database per customer.

## Consequences

- Schema and repositories must enforce tenant scope in the data-access layer from day one.
- Team/org tenancy is deferred until a real buyer asks.
- Cost and ops stay aligned with low ARPU ([ADR 0007](0007-pricing-trial-and-stripe-phasing.md)).
