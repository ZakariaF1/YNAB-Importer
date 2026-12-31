# ADR 0013 — Entra External ID sign-in and separate YNAB OAuth

**Status:** Accepted  
**Date:** 2026-12-31 (Europe/Bucharest)

## Context

The public importer is multi-user. Each signed-in person connects their own YNAB budget. The private agent kept a YNAB personal access token in local config. That token model does not fit a public app: a token in config is not a per-user grant, and it is not revoked by an in-app disconnect.

Sign-in and YNAB access are different grants. The app needs to know who the user is. YNAB needs the user’s own authorization to read payees and write transactions.

## Decision

- App sign-in is **Entra External ID**.
- YNAB access is a **separate YNAB OAuth** connect step. The user then picks a personal budget and account.
- Store YNAB tokens encrypted. Revoke them on disconnect.
- Do not use a shared YNAB personal access token as the public product path.
- The UI is **Angular**, talking to the ASP.NET API ([ADR 0002](0002-dotnet-semantic-kernel-azure-ai-foundry.md)).

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. YNAB personal access token, as the private agent did** | The YNAB API already works with a token in config. | Rejected for the public app. A shared or pasted token is not a per-user OAuth grant, and disconnect cannot revoke it cleanly. |
| **B. One login that is also the YNAB grant** | Fewer steps for the user. | Rejected. App identity and YNAB budget access are different systems. The user signs in, then connects YNAB. |
| **C. Entra External ID for sign-in, then a separate YNAB OAuth connect** | Matches a public multi-user app and YNAB’s OAuth flow. | **Chosen.** Tokens stay per user, encrypted, and revoked on disconnect. |

## Consequences

- The ARD names Entra External ID and YNAB OAuth. Diagrams already show both.
- Allowlist signup stays a product rule in [ADR 0007](0007-pricing-trial-and-stripe-phasing.md). This ADR does not open public signup.
- Keyless Foundry auth and least-privilege roles stay a later security baseline. They are not decided here.
