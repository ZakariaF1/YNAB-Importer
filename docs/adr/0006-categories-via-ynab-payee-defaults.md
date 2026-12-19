# ADR 0006 — Categories via YNAB payee defaults

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest); amended 2026-12-19

## Context

Users care about categorization in YNAB. Building an in-app category classifier duplicates YNAB behavior, expands AI scope, and fights the product cut (“importer with payee assist,” not “AI budget concierge”).

The importer does not assume a category. After a payee is chosen, YNAB uses that payee’s own rename and categorization settings. For the import to categorize as the user expects, those settings must already be correct in the user’s YNAB account.

## Decision

- The importer resolves **payees**, not categories.
- The **user is responsible** for correct payee and category management in their YNAB account: payee names, payee renaming / matching behavior, and each payee’s categorization settings.
- When a payee is known in YNAB, **YNAB applies that payee’s categorization settings** on import. The importer does not invent, guess, or override a category.
- Unknown / new payees stay **uncategorized** until the user sets them in YNAB.
- We do **not** invent or suggest categories in v1.
- Product docs and the review UI must say this: expected categorization depends on the user keeping YNAB payees and their category settings correct.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. In-app AI category classifier** | Users care about categories, and messy memos make categories look like an AI problem. | Rejected. It duplicates YNAB, expands AI scope and COGS, and turns the product into a budget concierge. The importer would then be making category assumptions the user did not set. |
| **B. Importer guesses or fills categories when YNAB payee settings are empty** | Would make first imports look complete. | Rejected. That is a category assumption. Empty or wrong YNAB payee settings stay a YNAB-account setup issue, owned by the user. |
| **C. Resolve payees; let YNAB apply the user’s payee rename and categorization settings** | Matches how YNAB already categorizes known payees. | **Chosen.** The user owns correct payee-category management in YNAB. Unknown payees stay uncategorized until the user sets them in YNAB. Preview stays focused on payee quality. Future category AI needs a separate ADR. |

## Consequences

- Preview UI focuses on payee match/suggest quality.
- Category accuracy depends on the user maintaining YNAB payee names, renaming behavior, and categorization settings. Document that the user is responsible for this, and that the importer makes no category assumption.
- If a known payee has no category setting in YNAB, the imported row follows YNAB’s behavior for that payee. The importer does not fill a category to compensate.
- Future category AI would need a separate ADR and would change positioning.
