# Sequence — merchant web search

For selected unmatched merchants the user may choose an in-app Foundry Luna + web-search report instead of no-web Luna. That choice spends a web-search credit, not also a Luna credit. Until Stripe the allowance is a Proposed one-time 10. Confirm is still required before YNAB commit. Web search never auto-runs.

```mermaid
sequenceDiagram
    actor User
    participant UI as Angular UI
    participant API as ASP.NET API
    participant DB as Postgres
    participant Foundry as Foundry gpt-6-luna + web_search

    User->>UI: Multi-select unmatched merchants
    User->>UI: Choose web search instead of Luna
    UI->>API: POST selected merchants
    API->>DB: Check web-search credits
    alt No web-search credits remain
        API-->>UI: Web search stops; Luna or manual map continue
    else Credits available
        loop Each unique merchant
            API->>Foundry: Luna + web_search
            Foundry-->>API: Merchant findings + suggested YNAB payee
        end
        API->>DB: Debit web-search credits per unique merchant
        API-->>UI: In-app report
        User->>UI: Approve, edit, or one-off on rows
        Note over User,UI: Human confirm still required before commit
    end
```
