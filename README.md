# YNAB-Importer

Public **statement → YNAB** importer with AI-assisted payee suggestion (Azure AI Foundry **gpt-6-luna** + Microsoft Agent Framework). Both AI actions call gpt-6-luna. No-web suggest spends a starting Luna balance of 200 unique merchants and a standing refill of 50. One no-web Luna request uses a saved batch size, default 10, range 10–50. Automatic Luna suggest is off by default and warns when enabled. The user may instead select merchants and spend a one-time 10 web-search credits. A payee dropdown prefills only when confidence is high. No bank-login automation.

Application code starts only after explicit **`GO TO CODE`**. Architecture docs are updated as decisions lock.

## Documentation

| Doc | Purpose |
| --- | --- |
| [docs/engineering-charter.md](docs/engineering-charter.md) | Engineering standards (layers, TDD/CI, ARD rules, UX) |
| [docs/ard.md](docs/ard.md) | Architecture Requirements Document (target architecture) |
| [docs/adr/README.md](docs/adr/README.md) | ADR index — when and how to record decisions |
| [docs/diagrams/README.md](docs/diagrams/README.md) | C4 context & containers, plus import and merchant web-search sequence diagrams (SVG + Mermaid) |

**How to view diagrams:** open the ARD or a diagram Markdown file with the default VS Code Markdown preview (**Ctrl+Shift+V**). Cursor’s inline Markdown toggle may not render SVG.
