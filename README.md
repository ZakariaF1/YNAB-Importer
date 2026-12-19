# YNAB-Importer

Public **statement → YNAB** importer with AI-assisted payee suggestion (Azure AI Foundry **gpt-6-luna** + Microsoft Agent Framework). Free suggest has no web search, a Proposed monthly cap of 250 unique merchants, and a Proposed per-import cap of 50. Luna auto-suggest is off by default and warns when enabled. The user may instead spend a Proposed one-time 10 web-search credits. No bank-login automation.

Application code starts only after explicit **`GO TO CODE`**. Architecture docs are updated as decisions lock.

## Documentation

| Doc | Purpose |
| --- | --- |
| [docs/engineering-charter.md](docs/engineering-charter.md) | Engineering standards (layers, TDD/CI, ARD rules, UX) |
| [docs/ard.md](docs/ard.md) | Architecture Requirements Document (target architecture) |
| [docs/adr/README.md](docs/adr/README.md) | ADR index — when and how to record decisions |
| [docs/diagrams/README.md](docs/diagrams/README.md) | C4 context & containers, plus import and merchant web-search sequence diagrams (SVG + Mermaid) |

**How to view diagrams:** open the ARD or a diagram Markdown file with the default VS Code Markdown preview (**Ctrl+Shift+V**). Cursor’s inline Markdown toggle may not render SVG.
