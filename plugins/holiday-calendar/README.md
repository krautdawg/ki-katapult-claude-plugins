# Holiday Calendar Builder

Turns a schedule into a calendar file that skips the right holidays. Lists public holidays for Germany (every state and regional variants such as Assumption Day in Catholic Bavarian communes), Austria and Switzerland, computed with correct movable feasts, plus German school holidays for 2026 to 2028 from the Kultusministerkonferenz. Builds RFC 5545 .ics files with recurring events, holiday exclusions and extra dates off, keeps local time across daylight-saving changes, shows a preview of every occurrence and checks its own output before offering the download. Also checks any .ics file and explains why it won't import. Every holiday result names its source and data date.

## Install

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install holiday-calendar@ki-katapult
```

## Example prompts

- Make an .ics for our Monday team meeting until July, skipping Brandenburg holidays.
- Turn this course timetable into events for Berlin, without school holidays.
- Which public holidays fall on weekdays in Bavaria in 2027?

## Files

Tools that read files take the file content (text, or base64 for binary files) or an HTTPS link to the file. Files attached in the chat are not passed to MCP servers.

## Not professional advice

Results are automated checks and calculations based on the published rules. They are not tax, legal or other professional advice. For decisions about your own case, ask a tax adviser, lawyer or other qualified professional.

## Links

- Website: https://plugins.ki-katapult.de/plugins/holiday-calendar
- Privacy: https://plugins.ki-katapult.de/privacy
- Terms: https://plugins.ki-katapult.de/terms
- Support: https://plugins.ki-katapult.de/support
