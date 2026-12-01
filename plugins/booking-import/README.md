# Bookkeeping Import Check

Bookkeeping Import Check validates bookings and bank exports against the published bookings batch format (Buchungsstapel) in DATEV format and writes a corrected file that a tax firm can import.

- Checks CSV and XLSX files against one pinned format version (header version 700, format version 13): header fields, unsigned amount plus debit/credit flag, account and contra account, document date, booking texts up to 60 characters, and the type and length of every field.
- Names every problem by row and field, with a fix.
- Repairs only what is certain: decimal commas, date layout, signed amounts, quoting, encoding and over-long texts. Every change is listed with its old and new value.
- Never invents accounts, dates or amounts and never drops records; what cannot be repaired is left as it is and named.
- Writes the header from the advisor number, client number, fiscal year start, account length and date range you give.
- Explains any field, for example the BU-Schlüssel, with type, length and an example.

Uploaded files are not stored, corrected files are deleted after 60 minutes, and IBANs are masked in chat responses. The plugin does not upload into DATEV or any accounting system, does not choose accounts and does not prepare tax returns. DATEV is a trademark of DATEV eG; this plugin is not affiliated with or endorsed by DATEV eG.

## Install

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install booking-import@ki-katapult
```

## Example prompts

- Check this bookings CSV before my tax advisor imports it.
- Convert this bank export into a bookings batch in DATEV format.
- Why does this import file fail? Fix dates and amounts.

## Files

Tools that read files take the file content (text, or base64 for binary files) or an HTTPS link to the file. Files attached in the chat are not passed to MCP servers.

## Not professional advice

Results are automated checks and calculations based on the published rules. They are not tax, legal or other professional advice. For decisions about your own case, ask a tax adviser, lawyer or other qualified professional.

## Links

- Website: https://plugins.ki-katapult.de/plugins/booking-import
- Privacy: https://plugins.ki-katapult.de/privacy
- Terms: https://plugins.ki-katapult.de/terms
- Support: https://plugins.ki-katapult.de/support
