# C4 Context — YNAB Statement Importer

```mermaid
C4Context
    title System Context — YNAB Statement Importer (target)

    Person(user, "YNAB user", "Exports bank statement; reviews payee suggestions")
    System(importer, "YNAB Statement Importer", "Upload → match/suggest payees → import to personal YNAB")

    System_Ext(bank, "Bank (user-side)", "User exports ING personal xlsx; no login by our system")
    System_Ext(ynab, "YNAB API", "Budgets, accounts, payees, transactions via OAuth")
    System_Ext(foundry, "Azure AI Foundry", "gpt-6-luna suggest; user-chosen web search")
    System_Ext(idp, "Entra External ID", "Sign-in / AuthN")

    Rel(user, bank, "Exports statement outside the app")
    Rel(user, importer, "Uploads statement; confirms suggestions")
    Rel(user, idp, "Signs in")
    Rel(importer, idp, "Validates identity")
    Rel(importer, ynab, "OAuth; read payees; write transactions")
    Rel(importer, foundry, "Luna suggest (capped, no web tool); user-chosen web search")
```
