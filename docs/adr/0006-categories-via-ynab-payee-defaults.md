# ADR 0006 — Categories via YNAB payee defaults

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

Users care about categorization in YNAB. Building an in-app category classifier duplicates YNAB behavior, expands AI scope, and fights the product cut (“importer with payee assist,” not “AI budget concierge”).

## Decision

- The importer resolves **payees**, not categories.
- When a payee is known in YNAB, **YNAB applies that payee’s default category** on import.
- Unknown / new payees stay **uncategorized** until the user sets them in YNAB.
- We do **not** invent or suggest categories in v1.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. In-app AI category classifier** | Users care about categories, and messy memos make categories look like an AI problem. | Rejected. It duplicates YNAB, expands AI scope and COGS, and turns the product into a budget concierge. |
| **B. Resolve payees; let YNAB apply payee defaults** | Matches how YNAB already categorizes known payees. | **Chosen.** Unknown payees stay uncategorized until the user sets them in YNAB. Preview stays focused on payee quality. Future category AI needs a separate ADR. |

## Consequences

- Preview UI focuses on payee match/suggest quality.
- Category accuracy depends on users maintaining YNAB payee defaults — document that clearly.
- Future category AI would need a separate ADR and would change positioning.
