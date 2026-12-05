# ADR 0001 — Statement upload, not bank automation

**Status:** Accepted  
**Date:** 2026-12-05 (Europe/Bucharest)

## Context

A private agent proved domain value with Playwright bank login, scheduled export, and machine-local state. A **public** multi-user product cannot assume that trust model: storing bank credentials, handling 2FA, or running headed browsers on behalf of strangers creates unacceptable security, compliance, and support risk.

## Decision

v1 (and the public product positioning) is a **statement → YNAB importer**:

- Users export statements from their bank and **upload** files.
- The system **never** stores bank credentials, automates bank login, or schedules bank scraping.
- Market “statement → YNAB with AI payee assist,” not “full bank sync.”

Bank adapters mean **file format parsers**, not bank credential connectors.

## Consequences

- ~70% of private-agent domain logic (parse, map, dedupe, import) remains relevant; credential/scraping paths stay out.
- Users must be able to obtain an export; UX and docs explain the export step.
- Scheduled “remind me to upload” may come later; automatic daily bank sync stays out until a separate, explicit decision.
