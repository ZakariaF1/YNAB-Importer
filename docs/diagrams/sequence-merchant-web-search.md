# Sequence — merchant web search

The user selects unmatched merchants and may request an in-app report from the same Foundry gpt-6-luna deployment with web search enabled. Content Safety runs on the original memo. The outbound query is merchant text after the identifier strip, not the full memo. That choice spends a web-search credit, not also a Luna credit. Until Stripe the allowance is a one-time 10, not a paid checkout. Confirm is still required before YNAB commit. Web search never auto-runs.

```mermaid
sequenceDiagram
    actor User
    participant UI as Angular UI
    participant API as ASP.NET API
    participant DB as Postgres
    participant Foundry as Foundry gpt-6-luna + web_search

    User->>UI: Multi-select unmatched merchants
    User->>UI: Request Web searches
    UI->>API: POST selected merchants
    API->>DB: Check web-search credits
    alt No web-search credits remain
        API-->>UI: Web search stops; Luna or manual map continue
    else Credits available
        loop Each unique merchant
            API->>API: Content Safety on original memo
            API->>API: Build merchant query and strip identifiers
            API->>Foundry: Luna + web_search
            Foundry-->>API: Merchant findings + suggested YNAB payee
        end
        API->>DB: Debit web-search credits per unique merchant
        API-->>UI: In-app report
        User->>UI: Approve, edit, or one-off on rows
        Note over User,UI: Human confirm still required before commit
    end
```
