# PDF Submission Pack

Job portals, funding programmes, tender platforms and building authorities want one PDF in a set order, under a size limit, sometimes as PDF/A. This plugin checks your files first (encrypted, damaged, empty or too large), then converts Word, Excel, PowerPoint, OpenDocument text, JPG and PNG files with faithful fonts and layout, puts everything into one PDF in your order with a bookmark per file and page numbers, and can add a cover sheet and a contents page. It compresses the pack to a target size and reports the size it reached, and it converts to PDF/A-2b and only reports conformance when the veraPDF validator passes the file. It also checks any PDF for PDF/A and explains each failed rule in plain language. Files are processed on our own servers in Germany and deleted after the request; the finished PDF is deleted after 60 minutes.

## Install

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install pdf-pack@ki-katapult
```

## Example prompts

- Combine these files into one PDF under 10 MB, in this order.
- Convert my documents to PDF/A for the tender portal.
- Make an application pack: cover letter, CV, certificates.

## Files

Tools that read files take the file content (text, or base64 for binary files) or an HTTPS link to the file. Files attached in the chat are not passed to MCP servers.

## Not professional advice

Results are automated checks and calculations based on the published rules. They are not tax, legal or other professional advice. For decisions about your own case, ask a tax adviser, lawyer or other qualified professional.

## Links

- Website: https://plugins.ki-katapult.de/plugins/pdf-pack
- Privacy: https://plugins.ki-katapult.de/privacy
- Terms: https://plugins.ki-katapult.de/terms
- Support: https://plugins.ki-katapult.de/support
