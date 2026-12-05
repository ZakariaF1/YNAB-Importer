# C4 Containers — YNAB Statement Importer

```mermaid
C4Container
    title Container diagram — YNAB Statement Importer (target)

    Person(user, "YNAB user")

    System_Boundary(app, "YNAB Statement Importer") {
        Container(web, "Web UI", "Browser", "Upload, preview, review, commit")
        Container(api, "API / App host", ".NET + SK", "Auth, jobs, quotas, SK payee agent")
        ContainerDb(db, "Postgres", "Shared DB", "Users, jobs, drafts, rules, AI meters")
        Container(blob, "Object storage", "Azure Blob", "Statement files (short TTL)")
        Container(kv, "Key Vault", "Azure", "Secrets / token encryption")
    }

    System_Ext(ynab, "YNAB API")
    System_Ext(foundry, "Azure AI Foundry")
    System_Ext(idp, "Identity provider")

    Rel(user, web, "HTTPS")
    Rel(web, api, "HTTPS / JSON")
    Rel(api, db, "Tenant-scoped SQL")
    Rel(api, blob, "Store / delete statements")
    Rel(api, kv, "Secrets")
    Rel(api, ynab, "OAuth + API")
    Rel(api, foundry, "Suggest completions")
    Rel(api, idp, "AuthN")
```
