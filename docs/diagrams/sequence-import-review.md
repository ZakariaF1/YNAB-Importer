# Sequence — import preview and confirm

Free path: upload → parse → matcher → preview unmatched merchants → multi-select or default-off Luna auto-suggest (no web) → human confirm → YNAB commit.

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
    alt Luna auto-suggest toggle on (default off)
        User->>UI: Enable Luna auto-suggest
        UI->>API: Request Luna for unmatched merchants
    else User multi-selects unmatched merchants
        User->>UI: Select merchants and request Luna suggest
        UI->>API: POST selected merchants
    end
    API->>DB: Check monthly and per-import Luna quota
    alt Quota remains
        loop Each unique unmatched merchant in quota
            API->>Foundry: Suggest payee (no web tool)
            Foundry-->>API: Payee from user list
        end
        API->>DB: Count 1 per unique merchant
    else Quota exhausted
        API-->>UI: Cap reached; manual map only
    end
    API-->>UI: Preview with Luna suggestions
    User->>UI: Map leftovers / accept / edit / skip
    UI->>API: Confirm decisions
    API->>DB: Save payee_rules for accepted maps
    API->>YNAB: Commit transactions
    YNAB-->>API: OK
    API-->>UI: Import result
```
