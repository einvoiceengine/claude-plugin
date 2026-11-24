---
description: Validate e-invoice files (XRechnung, ZUGFeRD / Factur-X, Peppol BIS, EN 16931, Facturae, KSeF) with the official rule sets
argument-hint: <file or glob>
---

Validate each invoice file matching `$ARGUMENTS` with the `validate_invoice` tool of the `einvoicing` MCP server, following the e-invoices skill. XML goes as text, PDF as base64 with `encoding: "base64"`.

Print one line per file: `OK` or `FAIL`, the detected format and version, the file name. Under each failing file list its errors as `rule id (line n): explanation → fix`. End with the count of valid and invalid files. Change no files.
