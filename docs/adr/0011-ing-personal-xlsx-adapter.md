# ADR 0011 — v1 accepts the ING personal spreadsheet only

**Status:** Accepted  
**Date:** 2026-12-31 (Europe/Bucharest)

## Context

[ADR 0001](0001-statement-upload-not-bank-automation.md) locked statement upload and treated bank adapters as file parsers. The first dialect was ING personal. The uploaded personal export is an `.xlsx` workbook, not a legacy `.xls`. The bank can also emit CSV or PDF, and the user can leave identity fields in the preamble or clear some of them.

A public importer receives whatever file the user actually downloaded. Hard-coding a header row, or requiring the user to uncheck identity fields, breaks when the preamble changes. CSV columns and a PDF page layout were not inspected. No ING business file was inspected.

## Decision

- v1 accepts the **ING personal `.xlsx`** export only.
- Find the transaction table by the header labels `Data`, `Detalii tranzactie`, `Debit`, `Credit`, and `Balanta`. Do not assume a fixed header row.
- Parse without AI. Keep the original memo. The field mapping, including which rows name a shop, lives in the [ARD](../ard.md).
- Tolerate the preamble whether or not CNP and address are present. Do not require the user to clear those fields.
- Auto-detect the supported file. CSV, PDF, legacy `.xls`, and ING business stay out until a real sample of that dialect is inspected. An unsupported file gets a clear error that asks for the ING personal spreadsheet.

## Alternatives

| Option | Why it was considered | Why it lost or won |
| --- | --- | --- |
| **A. Accept XLSX, CSV, and PDF in v1** | The bank download can offer more than one file type. | Rejected. PDF is a page layout, and deterministic table parse is the locked ingest path. CSV columns, delimiter, encoding, and preamble were not seen. Auto-detect means recognize a supported file or reject it. |
| **B. Require the spreadsheet and identity fields unchecked** | A smaller upload, and less identity data in storage. | Rejected as the parser contract. The inspected file already contains those preamble fields. Users will forget, and the bank may keep some identity fields. |
| **C. Treat ING business as the same five-column table** | Both are ING exports. | Rejected until a real business file is inspected. Older notes describe a different layout. Business stays a later adapter. |
| **D. ING personal `.xlsx` only; find the header by labels; tolerate optional preamble identity** | Matches the file that was inspected, and survives a shorter preamble. | **Chosen.** Help text can still suggest clearing identity fields. Missing CNP or address is success, not an error. |

## Consequences

- The ARD and diagrams say ING personal `.xlsx`, not XLS/CSV.
- Parser tests can use a synthetic workbook. The uploaded statement stays private.
- A later CSV, PDF, or ING business adapter needs its own sample and a superseding note if it changes this v1 cut.
- Column mapping, merchant extract, and row classes stay in the ARD. They are the first adapter’s parse rules, not a second product boundary.
