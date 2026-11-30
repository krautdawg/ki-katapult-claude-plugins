# KI Katapult plugins for Claude

Remote MCP tools for German business paperwork, hosted in Germany by Tim Eiko Neunzig (KI Katapult). No login needed.

## Install in Claude Code

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install <name>@ki-katapult
```

## Plugins

- `xrechnung-check`: Validates German e-invoices (XRechnung, ZUGFeRD / Factur-X) with the official KoSIT rules and explains every finding in plain language.
- `din5008-letter`: Lays out business letters to DIN 5008 (form A or B) as PDF and DOCX so the address fits a window envelope.
- `holiday-calendar`: Builds validated .ics calendars that skip the public and school holidays of a German state, Austria or Switzerland.
- `pdf-pack`: Bundles mixed files into one portal-ready PDF in the right order, with page numbers and bookmarks, under a size limit and optionally as validated PDF/A-2b.
- `einvoice-create`: Creates validated German e-invoices from invoice data in the chat, as XRechnung XML (UBL or CII) or as a ZUGFeRD PDF in profile EN 16931.
- `shift-roster`: Checks German shift rosters against the listed ArbZG rules and exports per-employee calendars and printable rosters.
- `travel-expenses`: Calculates German travel expenses with the official per-diem and mileage rates and creates a PDF and CSV report for your records or your employer.
- `booking-import`: Checks and repairs bookings batch files (Buchungsstapel) in DATEV format so a tax firm can import them without rework.
- `tender-deadlines`: Checks German public contracts against the EU thresholds and calculates the minimum VgV deadlines with holiday-aware dates, as a list, calendar file and PDF timeline.
- `a11y-audit`: Automated accessibility check (WCAG 2.1 A/AA) of one public web page in a real browser, with findings mapped to WCAG success criteria, a BFSG scope estimate and a PDF report.

Privacy: https://plugins.ki-katapult.de/privacy · Terms: https://plugins.ki-katapult.de/terms · Support: https://plugins.ki-katapult.de/support
