# Sequence — paid merchant web search

User selects unmatched merchants, generates an in-app report with Foundry Luna + web search, then applies payees onto preview rows. Confirm is still required before YNAB commit.

```mermaid
sequenceDiagram
    actor User
    participant UI as Angular UI
    participant API as ASP.NET API
    participant DB as Postgres
    participant Foundry as Foundry gpt-6-luna + web_search

    User->>UI: Multi-select unmatched merchants
    User->>UI: Generate web-search report
    UI->>API: POST selected merchants
    API->>DB: Check paid web-search credits
    alt Insufficient credits
        API-->>UI: Block / upgrade
    else Credits available
        loop Each unique merchant
            API->>Foundry: Luna + web_search
            Foundry-->>API: Merchant findings + suggested YNAB payee
        end
        API->>DB: Debit credits per unique merchant
        API-->>UI: In-app report
        User->>UI: Apply or edit payees on rows
        Note over User,UI: Human confirm still required before commit
    end
```
