---
name: e-invoices
description: Check, read, convert, create or repair European e-invoices (XRechnung, ZUGFeRD / Factur-X, Peppol BIS 3.0, EN 16931 UBL or CII, Facturae, KSeF FA(3)) with the einvoicing MCP server. Use when the user has an invoice XML or a ZUGFeRD / Factur-X PDF, asks whether an e-invoice is valid, why it was rejected (rule ids like BR-DE-15, BR-CO-16, PEPPOL-EN16931-R001), how to fix it, wants its contents as JSON, or wants to convert or generate one.
---

# European e-invoices

The `einvoicing` MCP server runs the official rule sets (KoSIT validator for XRechnung, the EN 16931 schematron, Peppol BIS 3.0, Factur-X / ZUGFeRD 2.5, Facturae 3.2.x, KSeF FA(3)). Its result decides validity. Never decide on your own that an invoice is valid or invalid, and never invent rule ids or fixes.

## Passing a document

- Read the file and pass XML as text in `document`.
- Pass a PDF (ZUGFeRD / Factur-X) as base64 with `encoding: "base64"`. Read it with a shell command such as `base64 -i invoice.pdf` rather than as text.
- Up to 2 MB per document. Documents are not stored unless `store: true` is sent; do not send it unless the user asks.

## Tasks

**Is it valid / why was it rejected.** Call `validate_invoice`. Report the status, the detected format and version, then each error with its rule id, the line, the explanation and the suggested fix from the result. Warnings come after errors and do not make the invoice invalid. If the user pasted a rejection message, the rule ids in it can be looked up with `explain_validation_error`.

**Fix it.** Call `repair_invoice` without `changes` to get the failing rules and the JSON fields involved with their current values. Propose the changes to the user. Amounts, tax data, bank details and party identifiers (VAT ids, Leitweg-ID, Peppol ids) must come from the user: ask for them and send `confirmAmounts: true` only after they confirmed. Then call `repair_invoice` with `changes`, save the returned document next to the original (for example `invoice.fixed.xml`) and show the new validation status. Never overwrite the original file.

**Read it.** `parse_invoice` returns EN 16931 business terms as JSON (BT-1 invoice number, BT-10 buyer reference, BT-112 total with VAT …). `get_invoice_summary` gives a short overview.

**Convert it.** `convert_invoice` converts between UBL and CII, to Peppol BIS, to a ZUGFeRD / Factur-X PDF, and Facturae or KSeF to EN 16931. The result is validated and round-trip checked; report anything the conversion lost.

**Create one.** `create_invoice` builds XRechnung, EN 16931, Peppol BIS or a ZUGFeRD PDF from JSON and validates it before returning it. Ask for missing seller, buyer, tax and payment data instead of making it up.

**Rules and deadlines.** `get_validation_rules` lists official rules by prefix, `get_supported_formats` the formats and their limits, `get_compliance_changes` rule and mandate changes with sources.

## Limits to state when relevant

- A valid result is a technical check against the official rules, not a statement of legal or tax correctness.
- The server does not send invoices to tax authorities and is not a Peppol access point.
- Test keys (`einv_test_…`) are free; live use needs a plan at https://einvoiceengine.com/pricing.
