# Accessibility Quick Audit

Accessibility Quick Audit checks one public web page that you manage for accessibility barriers and explains what matters for Germany's accessibility law (BFSG).

- Loads the page in a real browser (Chromium), in a desktop and a mobile viewport.
- Runs the axe-core rules for WCAG 2.1 level A and AA and maps every finding to its WCAG success criterion.
- Shows for each finding the rule, the criterion, the impact, the affected element (selector and a short HTML snippet) and how to fix it; contrast findings include the measured contrast ratio.
- Estimates from a few answers whether the BFSG likely applies to your service, including the micro-enterprise exemption, with legal references; public bodies get a note on the BITV 2.0.
- Creates a PDF report for a site owner or an agency, downloadable for 60 minutes.

One page per request, no crawling and no logins. Private-network and local addresses are refused. Automated checks find only part of the barriers and do not replace a manual audit; the plugin gives no certification or compliance statement and no legal advice.

## Install

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install a11y-audit@ki-katapult
```

## Example prompts

- Check my shop's checkout page for accessibility problems.
- Which of these findings matter for the BFSG?
- Explain the contrast errors on this page.

## Files

Tools that read files take the file content (text, or base64 for binary files) or an HTTPS link to the file. Files attached in the chat are not passed to MCP servers.

## Not professional advice

Results are automated checks and calculations based on the published rules. They are not tax, legal or other professional advice. For decisions about your own case, ask a tax adviser, lawyer or other qualified professional.

## Links

- Website: https://plugins.ki-katapult.de/plugins/a11y-audit
- Privacy: https://plugins.ki-katapult.de/privacy
- Terms: https://plugins.ki-katapult.de/terms
- Support: https://plugins.ki-katapult.de/support
