# Architecture Decision Records (ADRs)

ADRs capture **significant, durable** choices for this repository so future work does not re-litigate locked direction.

## When to write an ADR

Write an ADR when a decision:

- Changes product boundaries, trust model, tenancy, stack, hosting, or monetization shape
- Would be expensive to reverse (data model, cloud vendor, auth approach)
- Resolves an explicit open question in the [ARD](../ard.md) or Project plan
- Sets a default others must follow (e.g. “no bank credentials”)

Skip an ADR for routine implementation details, bug fixes, or choices that belong only in code comments.

## Status values

| Status | Meaning |
| --- | --- |
| **Proposed** | Recommended or directional; numbers or details may still change |
| **Accepted** | Locked for v1 (or named phase); change requires a superseding ADR |
| **Accepted for now** | Locked for the first deploy or named phase; revisit when that phase ends, without reopening a separate Accepted decision |
| **Superseded** | Replaced by a newer ADR (link it) |
| **Deprecated** | No longer in force; kept for history |

Do **not** mark TBD quantities as Accepted. Record the decision *direction* as Accepted and leave exact figures Proposed until freeze.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-statement-upload-not-bank-automation.md) | Statement upload, not bank automation | Accepted |
| [0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md) | .NET + Microsoft Agent Framework + Azure AI Foundry | Accepted |
| [0003](0003-azure-only-hosting.md) | Azure-only hosting | Accepted |
| [0004](0004-logical-multi-tenancy.md) | Logical multi-tenancy (shared DB) | Accepted |
| [0005](0005-ai-payee-suggest-human-confirm-caps.md) | AI payee suggest + human confirm + hard Luna caps | Accepted |
| [0006](0006-categories-via-ynab-payee-defaults.md) | Categories via YNAB payee defaults | Accepted |
| [0007](0007-pricing-trial-and-stripe-phasing.md) | Free Luna / web search; Stripe in v1.1 | Accepted v1 quotas; paid € and later credit price Proposed |
| [0008](0008-foundry-luna-free-paid-web-search.md) | Foundry gpt-6-luna for no-web suggest and merchant web search | Accepted |
| [0009](0009-v1-deterministic-redaction-not-language-pii.md) | v1 deterministic redaction; Azure Language PII later | Accepted |
| [0010](0010-poc-container-apps-and-cogs.md) | First deploy on Container Apps; proof-of-concept COGS | Accepted for now |
| [0011](0011-ing-personal-xlsx-adapter.md) | v1 accepts the ING personal spreadsheet only | Accepted |
| [0012](0012-evaluation-miss-list-no-platform.md) | Evaluation is a Postgres miss list, not a platform | Accepted |
| [0013](0013-entra-external-id-and-ynab-oauth.md) | Entra External ID sign-in and separate YNAB OAuth | Accepted |
| [0014](0014-poc-pricing-calculator-scenario.md) | Proof-of-concept pricing calculator scenario | Proposed |

## How to add one

1. Copy the next `NNNN` number (four digits).
2. Use kebab-case filename: `NNNN-short-title.md`.
3. Include **Status**, **Context**, **Decision**, **Alternatives**, **Consequences**.
4. In **Alternatives**, list the options that were actually considered, why each lost, and why the chosen option won. Do not reopen an Accepted decision in that section.
5. Link from this index and from the [ARD](../ard.md) where relevant.
