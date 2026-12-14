# E-Invoicing plugin for Claude Code

Check, read, convert, create and repair European e-invoices from Claude Code: XRechnung, ZUGFeRD / Factur-X (XML or PDF), Peppol BIS 3.0, EN 16931 (UBL and CII), Facturae and KSeF FA(3). The plugin connects Claude to the [einvoiceengine.com](https://einvoiceengine.com) MCP server, which validates with the official rule sets. Validity is decided by those rules, never by a language model.

## Install

```
/plugin marketplace add einvoiceengine/claude-plugin
/plugin install einvoicing@einvoiceengine
```

Then run `/mcp`, pick `einvoicing` and sign in. The sandbox is free and needs no credit card.

To use an API key instead of signing in, add the server yourself with a header and skip the plugin's server:

```bash
claude mcp add --transport http einvoicing https://einvoiceengine.com/mcp --header "Authorization: Bearer $EINV_KEY"
```

Create a key with the `mcp` scope at https://einvoiceengine.com/dashboard/keys. Test keys start with `einv_test_`.

## What you get

| | |
|---|---|
| `/einvoicing:check-invoice <files>` | validate files, one line per file, errors with rule id, line and fix |
| `/einvoicing:fix-invoice <file> [rejection message]` | explain a rejection and repair the file; asks before changing amounts, tax data or identifiers |
| skill `e-invoices` | Claude uses the server whenever you ask about an e-invoice, a rule id like BR-DE-15 or a conversion |

MCP tools: `validate_invoice`, `parse_invoice`, `convert_invoice`, `create_invoice`, `repair_invoice`, `check_inbound_invoice`, `get_invoice_summary`, `explain_validation_error`, `compare_invoice_versions`, `get_validation_receipt`, `check_invoice_release_readiness` and twelve more. See the [MCP docs](https://einvoiceengine.com/docs/mcp).

## Example

```
> /einvoicing:check-invoice samples/*.xml

FAIL  XRechnung 3.0 (UBL)  samples/xrechnung-ubl-invalid.xml
      BR-CO-16 (line 88): The amount due must equal the total with VAT minus the paid amount plus rounding.
        → Recalculate the amount due, or fix the paid or rounding amount.
      BR-DE-15 (line 2): XRechnung requires the buyer reference (BT-10), for German public buyers the Leitweg-ID.
        → Set cbc:BuyerReference to the Leitweg-ID supplied by the buyer.
OK    XRechnung 3.0 (UBL)  samples/xrechnung-ubl-valid.xml

1 valid, 1 invalid
```

Sample invoices to try: https://einvoiceengine.com/samples/xrechnung-ubl-invalid.xml and https://einvoiceengine.com/samples/xrechnung-ubl-valid.xml

## Notes

- Documents are not stored unless you ask for it.
- A valid result is a technical check against the official rules, not a statement of legal or tax correctness. The server does not send invoices to authorities and is not a Peppol access point.

MIT licence.
