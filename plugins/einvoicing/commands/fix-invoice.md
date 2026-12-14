---
description: Explain why an e-invoice was rejected and repair it, asking before any amount, tax or identifier change
argument-hint: <file> [rejection message]
---

Repair the e-invoice in `$ARGUMENTS` with the `einvoicing` MCP server, following the e-invoices skill:

1. `repair_invoice` without `changes` to get the failing rules and the fields involved. If a rejection message was given, look up its rule ids with `explain_validation_error` too.
2. Explain each problem in plain words and propose the change for each field.
3. Ask the user for every amount, tax value, bank detail and party identifier; never guess them.
4. Apply the changes with `repair_invoice`. If it answers `confirmation_required`, show every change from `untrusted.changes` (field, current value, new value), wait for the user's explicit approval, then call again with the same changes plus `confirmationToken`.
5. Save the returned document next to the original as `<name>.fixed.<ext>` and show the new validation result.
