# Sequence — import preview and confirm

Import path: upload → parse → matcher → preview unmatched merchants → select merchants for Luna searches, or enable default-off automatic Luna after the warning → Content Safety on the original memo and identifier strip → review each row with Approve, Edit, or One-off → YNAB commit. The review row still shows the original memo. Selected merchants can also spend web-search credits. Both actions call gpt-6-luna.

```mermaid
sequenceDiagram
    actor User
    participant UI as Angular UI
    participant API as ASP.NET API
    participant DB as Postgres
    participant Foundry as Foundry gpt-6-luna
    participant YNAB as YNAB API

    User->>UI: Upload ING export
    UI->>API: POST statement
    API->>API: Parse + detect adapter
    API->>DB: Load payee cache + payee_rules
    API->>API: Deterministic match
    API-->>UI: Preview matched and unmatched rows
    alt Automatic Luna toggle on (default off)
        User->>UI: Enable automatic Luna
        UI-->>User: Warn: no web, spends Luna balance, one batch
        UI->>API: Request Luna for one batch
    else User selects unmatched merchants
        User->>UI: Select merchants and request Luna searches
        UI->>API: POST selected merchants
    end
    API->>DB: Check Luna balance and saved batch size
    alt Balance remains
        loop Each unique unmatched merchant in this batch
            API->>API: Content Safety on original memo
            API->>API: Strip identifiers from outbound memo
            API->>Foundry: Suggest payee (no web tool)
            Foundry-->>API: Payee, merchant string, confidence
        end
        API->>DB: Count 1 per unique merchant on Luna balance
    else Luna balance is 0
        API-->>UI: Luna balance empty; web search if credits remain, or manual map
    end
    API-->>UI: Preview with suggestions
    User->>UI: Approve, edit, or one-off; high confidence prefills payee, otherwise payee required
    UI->>API: Confirm decisions
    API->>DB: Save payee_rules only for Approve
    API->>YNAB: Commit transactions
    YNAB-->>API: OK
    API-->>UI: Import result
```
