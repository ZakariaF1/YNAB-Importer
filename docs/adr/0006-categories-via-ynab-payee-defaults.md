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

## Consequences

- Preview UI focuses on payee match/suggest quality.
- Category accuracy depends on users maintaining YNAB payee defaults — document that clearly.
- Future category AI would need a separate ADR and would change positioning.
