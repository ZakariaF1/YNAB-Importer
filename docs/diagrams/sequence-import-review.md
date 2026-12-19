# Sequence — import preview and confirm

Free path: upload → parse → matcher → optional capped Luna suggest (no web) → human confirm → YNAB commit.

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
    alt Unmatched rows and Luna quota remains
        API->>Foundry: Suggest payee (no web tool)
        Foundry-->>API: Payee from user list
    end
    API-->>UI: Preview rows
    User->>UI: Map leftovers / accept / edit / skip
    UI->>API: Confirm decisions
    API->>DB: Save payee_rules for accepted maps
    API->>YNAB: Commit transactions
    YNAB-->>API: OK
    API-->>UI: Import result
```
