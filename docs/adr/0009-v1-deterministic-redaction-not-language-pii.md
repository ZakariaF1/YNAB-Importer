# ADR 0009 — v1 deterministic redaction; Azure Language PII later

**Status:** Accepted  
**Date:** 2026-12-24 (Europe/Bucharest); review-row reason recorded 2026-12-24

## Context

Statement memos can contain IBANs, account numbers, emails, phones, and personal codes. The ARD already says Luna should not see full account numbers when they can be stripped, and user-chosen web search should send a redacted merchant query. That redaction was still unspecified.

The AI-103 learning path *Develop natural language solutions in Azure* covers Azure Language text analysis, speech, and translation. Azure Language PII detection supports Romanian and can detect IBANs and a Romania personal numeric code. Built-in named entity recognition is not listed for Romanian. Bank-account-number detection is still preview.

v1 needs a redaction rule that coding can implement. Adding Azure Language, speech, or translation would expand the product and the trust boundary.

## Decision

1. **v1 redaction is deterministic and lives in the ASP.NET API.** Content Safety still runs on the original memo. If the memo is allowed, the API strips IBANs, account-number-like identifiers, emails, phones, and Romania personal numeric codes from the outbound Luna or web-search payload. The model does not choose the redaction tool.
2. **The review row keeps the original memo.** Redaction applies only to text sent to Foundry or web search. The user still sees the bank memo when approving a payee. The original memo is how the user maps a transfer between their own accounts, or a transaction from a family member, to the right YNAB payee. A redacted review memo would hide the names and transfer text that mapping needs. A later Azure Language PII update still applies only to outbound AI and web-search payloads, unless a later ADR says otherwise.
3. **Web search sends a merchant query, not the full memo.** After the identifier strip, the query keeps merchant and organization text. Do not strip organization or merchant names, or the search query disappears. Sending the merchant query keeps transfer-memo person names out of web search without a name detector.
4. **Luna payloads strip account identifiers.** Person names may remain on a Luna payload when the memo needs them for a payee suggestion. They still stay out of logs. Catching names that a pattern strip misses is part of the later Azure Language PII check.
5. **Azure Language PII detection is out of v1.** A later update may replace or strengthen the deterministic strip, after a check on anonymized ING memos. That later work belongs with the guardrail and threat-model pass.
6. **Out of v1:** Azure Language MCP as a payee-agent tool, built-in or custom NER for merchant extraction, speech-to-text, text-to-speech, Voice Live, and Azure Translator. Translating memos would change the merchant string used for matching and saved rules. A later Romanian or English UI is ordinary app localization.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Send the raw memo to Luna and web search** | Simplest path. The model sees every token in the bank text. | Rejected. Account identifiers would leave the app. The ARD already requires stripping when possible. |
| **B. Azure Language PII detection in v1** | Romanian PII support, IBAN detection, and a dedicated redaction service from the AI-103 language path. | Rejected for v1. It adds a Foundry Tools dependency, cost, and false-positive risk before the ING fixture and threat-model pass exist. Bank-account-number detection is still preview. |
| **C. Language MCP server as a payee-agent tool** | The agent could choose language detection, entity recognition, or PII redaction. | Rejected. Redaction must happen before the model sees the text. Letting the model choose tools widens prompt-injection risk. The payee agent stays on `SearchPayees` and `ProposeKeyword`. |
| **D. Built-in NER, speech, or Translator in v1** | Could extract merchants, accept spoken input, or translate memos. | Rejected. Built-in NER is not listed for Romanian. Speech has no import job. Translating memos would change matching and saved merchant strings. |
| **E. Deterministic API redaction in v1; Azure Language PII later** | Meets the existing confidentiality rule without a new AI service. Leaves a later upgrade path. | **Chosen.** The review UI keeps the original memo. Outbound Luna and web-search payloads are stripped first. |

## Consequences

- Parse, match, and the review UI keep the original memo. Only the outbound AI and web-search payloads are redacted. The user uses that original memo to map transfers between their own accounts and transactions from family members.
- Content Safety stays a separate check. Redaction does not replace harm or prompt-attack filtering.
- A later Azure Language PII update needs its own check on anonymized ING memos and a superseding note if it replaces the deterministic strip.
- Logs still must not store full memos, raw prompts, or full web-search payloads ([ARD](../ard.md)).
