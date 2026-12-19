# C4 Containers — YNAB Statement Importer

```mermaid
C4Container
    title Container diagram — YNAB Statement Importer (target)

    Person(user, "YNAB user")

    System_Boundary(app, "YNAB Statement Importer") {
        Container(web, "Web UI", "Angular SPA", "Upload, preview, review, merchant web-search report, commit")
        Container(api, "API / App host", ".NET + Agent Framework", "Auth, jobs, quotas, payee agent")
        ContainerDb(db, "Postgres", "Shared DB", "Users, jobs, drafts, rules, Luna and web-search meters")
        Container(blob, "Object storage", "Azure Blob", "Statement files (short TTL)")
        Container(kv, "Key Vault", "Azure", "Secrets / token encryption")
    }

    System_Ext(ynab, "YNAB API", "OAuth + import")
    System_Ext(foundry, "Azure AI Foundry", "gpt-6-luna · Luna no web · user-chosen web_search")
    System_Ext(idp, "Entra External ID", "Sign-in / AuthN")

    Rel(user, web, "HTTPS")
    Rel(web, api, "HTTPS / JSON")
    Rel(api, db, "Tenant-scoped SQL")
    Rel(api, blob, "Store / delete statements")
    Rel(api, kv, "Secrets")
    Rel(api, ynab, "OAuth + API")
    Rel(api, foundry, "Luna suggest; user-chosen web search")
    Rel(api, idp, "AuthN")
```
