# ADR 0012 — Evaluation is a Postgres miss list, not a platform

**Status:** Accepted  
**Date:** 2026-12-31 (Europe/Bucharest)

## Context

Traces cannot say whether a payee suggestion was right. Application Insights stays redacted: no memos, merchant names, or payee names ([ARD](../ard.md)). A production Approve is product usefulness. It is not proof the merchant was identified.

The user asked whether a platform such as Phoenix, or a Foundry trace scorer, should be the evaluation system. Saved rules already improve the next import for that user ([ADR 0005](0005-ai-payee-suggest-human-confirm-caps.md)). An Edit can be a wrong suggestion, a payee preference, or a user mistake. The list is for a person to read. It is not a score.

## Decision

- Keep saved merchant-string rules. Approve or Edit saves the rule. One-off does not.
- Keep a tenant-scoped **miss list in Postgres**. Each row stores the merchant string, the suggested payee, the chosen payee, Approve / Edit / One-off, and the ids needed to find the import. The full memo stays off the row. Account delete removes the rows. Keep the rows **90 days**.
- Before a change ships, run the synthetic ING personal practice file and its answer key.
- Do not add an evaluation platform in v1. Phoenix stays out. Foundry’s built-in scorers stay out. Azure can mark the same miss rows later, when the list is too large to read by hand.
- Application Insights stays the redacted operations trace. Do not put merchant strings or payee names on the trace so a platform can score them.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Phoenix, Foundry evaluation, or a similar platform as the score of record** | A production product often wants a dashboard, datasets, and prompt comparison. | Rejected for v1. Those tools still need labeled cases and readable content. Built-in scores such as relevance do not answer whether a cash row was left as cash, or whether an Edit was a real miss. |
| **B. Put the merchant string and the user’s payee decision on the trace** | The operator could read mismatches in Foundry Observability. | Rejected. Payee names and merchant strings are customer labels. Anyone who can read the trace workspace would see them. Account delete also removes Postgres rows more directly than a trace purge. |
| **C. Keep only job-summary counts of Approve, Edit, and One-off** | The counts already survive draft expiry. | Rejected as the only record. A count cannot show which merchant was edited. |
| **D. Saved rules, a Postgres miss list, and a practice file before a change ships** | The next import improves for that user. A person reads the miss list. The practice file checks parse and the shop versus not-shop cases. | **Chosen.** No evaluation platform. An Edit is a lead, not a verdict. |

## Consequences

- Postgres holds the miss list beside the other tenant data. The review screen does not change.
- The practice workbook and answer key stay synthetic. They do not use the uploaded statement.
- A later platform is allowed only if it reads the miss list or fixtures, and still keeps merchant names and payee names out of Application Insights.
- Human confirm stays required. A passing practice run does not import a row.
